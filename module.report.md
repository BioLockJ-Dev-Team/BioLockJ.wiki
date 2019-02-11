**[biolockj.module.report](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/package-summary.html)** modules process [ParserModule](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModule.html) output, merges the OTU tables with the metadata, and can generate various reports and notifications.

| Module | Config | Description | 
| :--- | :--- | :--- | 
| [Email](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/Email.html) | *mail.encryptedPassword*<br> *mail.from*<br> *mail.smtp.auth*<br> *mail.smtp.host*<br> *mail.smtp.port*<br> *mail.smtp.starttls.enable*<br> *mail.to* | Notify user pipeline is complete by emailing out the pipeline summary. | 
| [JsonReport](https://msioda.github.io/BioLockJ/docs/biolockj/module/report/JsonReport.html)  | N/A | This module builds a JSON file from the [ParserModule](https://msioda.github.io/BioLockJ/docs/biolockj/module/implicit/parser/ParserModule.html) output. |