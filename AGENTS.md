# MageSuite_EmailAttachments

## Overview

- Module: `MageSuite_EmailAttachments`
- Namespace: `MageSuite\EmailAttachments`
- Package: `creativestyle/magesuite-email-attachments`
- GitLab repo: `magesuite/email-attachments`
- Project: reusable MageSuite module
- Depends on:
  - `Magento_Config` (declared): file backend model for the upload fields
  - `magento/framework` >= 103.0.8 (Magento 2.4.8): Symfony Mime based `EmailMessage`
  - `Magento_Newsletter`, `Magento_Sales` (not declared): newsletter transport builder preference, `sales_email/order/*` template paths
- Admin config: Stores > Configuration > Sales > Sales Emails > New Order Confirmation Email Attachments (`sales_email/attachments`)
- Config reader: `Helper/Configuration.php`

## Summary

Lets every email sent through Magento's template transport builder carry file attachments: the module replaces the framework `TransportBuilder` with its own copy that adds `addAttachment($filePath)` and `addAttachmentFromContent($content, $fileName, $mimeType)`, and `EmailMessage` with a subclass that builds a multipart body. On top of that, up to three files (pdf, doc, docx, odt, e.g. terms and conditions) uploaded per store view in the admin are attached automatically to new order confirmation emails for customers and guests. `magesuite-erp-connector` uses the content-based method.

## Features

### 1. Attachment-capable transport builder (IPET-273, MGS-5450)

- Entry: preferences in `etc/di.xml` (global): `Magento\Framework\Mail\Template\TransportBuilder` -> `Mail/Template/TransportBuilder.php`, `Magento\Framework\Mail\EmailMessage` -> `Mail/EmailMessage.php`
- Logic:
  - `addAttachment()` skips empty or missing paths silently; type from `mime_content_type()`, base64 encoded
  - `addAttachmentFromContent()` skips silently when content, file name or type is empty (IPET-273: no temporary file needed)
  - `prepareMessage()` creates the message and calls `EmailMessage::addAttachments()`, which wraps the original body and the parts into a Symfony `MixedPart`; `reset()` clears the attachments after each `getTransport()`
- Gotchas:
  - `Mail/Template/TransportBuilder.php` is a copy of Magento's class with private state of its own (block between the `MODIFICATION` markers is the custom part); Magento fixes to the original class are not inherited, so compare it on every Magento upgrade
  - the global preference also replaces the integration test framework's `TransportBuilderMock`, so tests of other modules may send through the real transport (IPET-3736; isolated in the test setup, the preference itself stays)
  - callers that type-hint the framework class must check `method_exists()` or depend on this module to use the new methods

### 2. Order confirmation attachments

- Entry: `Plugin/Mail/Template/TransportBuilder/AddAttachments.php`, after `setTemplateOptions()` on the module's own `TransportBuilder`, global, no sortOrder
- Config: `sales_email/attachments/attachment_first`, `attachment_second`, `attachment_third` (file fields, store view scope, backend `Model/Config/Backend/EmailAttachment.php` limits extensions to pdf, doc, docx, odt); no defaults
- Logic:
  - runs only when the template identifier equals the configured `sales_email/order/template` or `sales_email/order/guest_template` of the store from `templateOptions['store']`
  - files are read from `pub/media/sales/store/order/attachments/<stored value>`; the stored value carries the scope prefix (`scope_info`)
  - the field list comes from `Model/AttachmentList.php` (`first`, `second`, `third` in `etc/di.xml`)
- Gotchas:
  - relies on `setTemplateIdentifier()` being called before `setTemplateOptions()`, as Magento's `SenderBuilder` does; other order of calls attaches nothing
  - a configured but deleted file is skipped without any log entry

## Dead code

- `Model/Queue/NewsletterTransportBuilder.php` is an empty subclass of `Magento\Newsletter\Model\Queue\TransportBuilder`, set as its preference in `etc/di.xml`; it changes nothing (that class does not extend the module's builder). Unclear whether it is still needed; it dates from an early "fix newsletter module" commit
- `Model/AttachmentListInterface.php` has no preference; the plugin injects the concrete `AttachmentList`

## Known inaccuracies

- `etc/module.xml` sequences only `Magento_Config`; `Magento_Newsletter` (preference target) and `Magento_Sales` are missing
- `etc/changelog.xml` ends at 3.0.6 (2023); the 2.4.8 rewrite of `EmailMessage` (LOWA-764, MGS-5450) and the restored `addAttachmentFromContent()` (IPET-3267) are not listed
- composer description says "PDF attachments", but doc, docx and odt are allowed as well

## Tests

- `Test/Integration/Mail/Template/TransportBuilderTest.php`: file attachment, missing file skipped, attachment from content
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-email-attachments/Test/Integration/` (run as in `mgs-cli`)
- Not covered: the order confirmation plugin and its template matching
