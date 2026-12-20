# Salesforce Utils

Reusable Apex services for the work that repeats in every Salesforce project: HTTP callouts, emails, custom notifications, Salesforce Files and collection handling. Each one is a single entry point, so defaults, limits and errors are handled the same way everywhere. Each utility lives in its own folder, with its own doc, and installs on its own: take only what you need.

## Utilities

- **HttpCalloutService** — centralized service for outbound HTTP callouts (GET/POST/PUT/PATCH/DELETE, JSON helpers, consistent error handling). See [`http-callout-service/`](http-callout-service/) for usage examples.
- **EmailService** — centralized service for outbound emails (templated, ad-hoc, attachments, CC/BCC/reply-to, consistent error handling). See [`email-service/`](email-service/) for usage examples and how to configure its `Email_Service_Setting__mdt` default.
- **NotificationService** — centralized service for custom notifications (the bell icon), with helpers to notify a record's followers, its owner, or explicit users, and consistent error handling. See [`notification-service/`](notification-service/) for usage examples and how to set up a Custom Notification Type.
- **FileService** — centralized service for Salesforce Files (ContentVersion / ContentDocument / ContentDocumentLink): create files and new versions, link and unlink them to records with every ShareType and Visibility option, update links, list a record's files, download (Blob, Base64, or URL), public links, and consistent error handling. See [`file-service/`](file-service/) for usage examples and the ShareType/Visibility rules.
- **CollectionUtils** — static helpers for the collection work that repeats in every trigger and service: extract Ids and values, group, index, filter, detect field changes (including "changed to"), sum/min/max and rollups per parent, and split a list into chunks. Fields are passed as tokens (`Opportunity.AccountId`), so a typo doesn't compile. See [`collection-utils/`](collection-utils/) for the full reference and examples.

## Related frameworks

These used to live here too. Each one is now its own project, with its own docs, tests and one-click deploy:

- [Trigger Handler Framework](https://github.com/geronimo-olivera/Trigger-Handler-Framework) — metadata-driven trigger dispatch with a recursion guard.
- [Field Transition Framework](https://github.com/geronimo-olivera/Field-Transition-Framework) — blocks a field change until configurable conditions are met, with a Lightning checklist.
- [Async Apex Framework](https://github.com/geronimo-olivera/Async-Apex-Framework) — retries, failure emails and on/off switches for Batch and Queueable Apex.

## Permissions

None of the services need a custom permission set, but a few need setup that admins tend to have and other users don't: access to an External Credential for callouts, profile access to the Org-Wide Email Address for emails, and file ownership for deleting files. Each doc has a **Permissions** section with the details.

## Tests

Every service has its own test class, including tests that run as a standard user with `System.runAs`. Each test class uses nothing outside its own utility's folder, so every utility's tests pass when it's deployed alone. They pass in a clean scratch org and in an org with Experience Cloud. To run them in a scratch org:

```bash
sf org create scratch --definition-file config/project-scratch-def.json --alias utils --duration-days 1 --target-dev-hub <your-dev-hub>
sf project deploy start --manifest manifest/package.xml --target-org utils
sf apex run test --target-org utils --test-level RunLocalTests --code-coverage --wait 20
```

## Install

Each utility deploys on its own. Clone this repo, then deploy the folder you need:

| Utility | Command | VS Code manifest |
|---|---|---|
| HttpCalloutService | `sf project deploy start --source-dir http-callout-service --target-org <your-org>` | [`manifest/http-callout-service.xml`](manifest/http-callout-service.xml) |
| EmailService | `sf project deploy start --source-dir email-service --target-org <your-org>` | [`manifest/email-service.xml`](manifest/email-service.xml) |
| NotificationService | `sf project deploy start --source-dir notification-service --target-org <your-org>` | [`manifest/notification-service.xml`](manifest/notification-service.xml) |
| FileService | `sf project deploy start --source-dir file-service --target-org <your-org>` | [`manifest/file-service.xml`](manifest/file-service.xml) |
| CollectionUtils | `sf project deploy start --source-dir collection-utils --target-org <your-org>` | [`manifest/collection-utils.xml`](manifest/collection-utils.xml) |

To deploy them all, use [`manifest/package.xml`](manifest/package.xml). In VS Code, right-click a manifest and choose **SFDX: Deploy Source in Manifest to Org**. Each deploy includes the utility's test class.

## License

Released under the [MIT License](LICENSE).
