# MageSuite_WidgetNotificationModal

## Overview

- Module: `MageSuite_WidgetNotificationModal`
- Namespace: `MageSuite\WidgetNotificationModal`
- Package: `creativestyle/magesuite-widget-notification-modal`
- GitLab repo: `magesuite/widget-notification-modal`
- Project: reusable MageSuite module (built for campaign popups of several clients: TOYS, RK, LP)
- Depends on:
  - `MageSuite_FileUpload`: file chooser for image parameters and `ParseFilePathFromMediaDirectoryUrl`
  - `MageSuite_Frontend`: `Helper\Customer::isLoggedIn()` used in the template
  - `MageSuite_ThemeHelpers` (not declared): `Helper\ImageType`, `Block\Cms\CacheableBlock` used in the template
  - `Magento_Widget`, `Magento_Cms` (not declared): preferences on widget instance model and layout tab, CMS page collection
  - theme-creativeshop: `css/notification-modal-widget.css` and styles in `src/MageSuite_WidgetNotificationModal/`

## Summary

Adds the "Notification modal" widget (`notification_modal`) that shows a CMS block in a Magento UI modal (popup or slide) for campaigns, rendered into a `notification.modal.wrapper` container at the end of `page.wrapper`. It supports automatic opening after a delay or inactivity, trigger selectors, date range, user type (all, logged-in, guest, abandoned cart), primary and secondary reopen policies stored in cookies/sessionStorage, and copy-to-clipboard for coupon codes. It also extends the admin widget instance form with a "CMS Pages / Specified Page" layout option for every widget type.

## Features

### 1. Notification modal widget (TOYS-625)

- Entry: `etc/widget.xml` (`Block/Widget/NotificationModal.php`, empty block), template `view/frontend/templates/widget/notification-modal.phtml`, JS widget `mgs.notificationWidgetModal` in `view/frontend/web/js/notification-modal.js`; container in `view/frontend/layout/default.xml`
- Logic:
  - `user_type` logged/guest decided server-side from HTTP context (`MGS-5136`); `abandoned_cart` opens only on the first page of a browser session when `mage-cache-storage` cart `summary_count` > 0
  - date range (`date_from`/`date_to`, admin `datetime-local` input from `Block/Adminhtml/Widget/DatePicker.php`) is checked in the browser against the visitor's clock
  - opens immediately when none of `show_after`, `show_after_inactivity`, `trigger_selectors` is set
  - `.coupon-code` elements (or the nearest `.copy-coupon-code` that holds exactly one code) copy their text to the clipboard and get class `copied` (RK-2341, RK-2424)
- Gotchas:
  - the modal ID and therefore all cookie/sessionStorage keys (`cs-notification-modal-<id>-seen`, `-open-count`) use the block name, which Magento regenerates as a random hash on every widget instance save: saving the widget shows it again to everyone
  - every click on `a`, `button:not(.tocart)` or `.cs-image-teaser__cta` inside the modal is `preventDefault`ed, closes the modal and follows a link after 500 ms (LP-2261 race-condition workaround); form submit buttons in the CMS block therefore do not work, `target="_blank"` is ignored
  - content mode `image` is labelled "temporary disabled"; the template outputs the stored value as `src` and the condition `$canShowBlockToUser && (cms...) || (image...)` skips the user-type check for image mode

### 2. Reopen policies (RK-696, TOYS-657, LP-2252)

- Entry: `notification-modal.js`, `_getShouldBeDisplayed()`, `_onModalClosed()`, `_handleReopenPolicy()`
- Logic:
  - `never`: 365-day cookie; `days`: cookie for `cookie_expiration` days (fallback 3); `session`: sessionStorage; `always`: no flag; `always_absolute`: closing records nothing
  - `secondary_reopen_policy` applies from the second close on, only when set
  - `reopen_after` (seconds since last close) and `reopen_on_pages` (body selectors) control reopening on later page views; the open counter lives in a session cookie
- Gotchas:
  - after the first close `openModal` is replaced by a no-op unless both `reopen_after` and `reopen_on_pages` are set, so trigger selectors and in-page reopen timers stop working on that page view

### 3. Widget on specific CMS pages (RK-695, HAKA-2029, MGS-5471)

- Entry: preference `Model/Widget/Instance.php` for `Magento\Widget\Model\Widget\Instance` (`etc/di.xml`, global); preference `Block/Adminhtml/Widget/Instance/Edit/Tab/Main/Layout.php` (`etc/adminhtml/di.xml`) with template `view/adminhtml/templates/instance/edit/layout.phtml`
- Logic:
  - adds a "CMS Pages / Specified Page" group listing all CMS pages as `<title> | <store code>`; saved as layout handle `cms_page_view_id_<identifier with / replaced by _>`
  - `Instance::beforeSave()` is a full copy of the core method plus the `specified_cms_page` branch; also fixes the specific-categories handles (TOYS-1531)
- Gotchas:
  - both preferences affect every widget type, not only the notification modal
  - `beforeSave()` and the admin template are copies of core code ("aligned with Magento 2.4.8"); re-align them on every Magento upgrade (MGS-5471 broke adding layout updates)
  - the handle is identifier-based: pages with the same URL key in different stores share it

### 4. Image parameter URL conversion

- Entry: `Plugin/MageSuiteFileUpload/Model/Widget/ReplaceUrlToWidgetImages.php` (before `Magento\Widget\Model\Widget::getWidgetDeclaration`, sortOrder 50) and `Plugin/MagentoWidget/Model/Widget/Instance/ReplaceUrlToWidgetImages.php` (before `Instance::setData('widget_parameters')`, sortOrder 100), both `etc/adminhtml/di.xml`
- Logic:
  - converts admin media directive URLs in `image_mobile`/`image_desktop` into media-relative paths
- Gotchas:
  - `ParseFilePathFromMediaDirectoryUrl::execute()` returns `''` for anything that is not a directive URL, so an already-converted path passed through again is blanked

## Known inaccuracies

- `Model/Widget/Instance.php` injects `PageRepositoryInterface` but never assigns or uses it
- `etc/changelog.xml` ends at 2.0.0; RK-2341, RK-2424, PROS-224 and TOYS-1531 are not listed. PROS-224 in Jira is titled "Amasty forms stats", unrelated to the CMS-page chooser fix it is cited for
- `module.xml` sequence misses `Magento_Widget`, `Magento_Cms`, `MageSuite_ThemeHelpers`; `composer.json` requires only `magesuite-file-upload`

## Tests

- None in the package; JS behaviour is untested
