## Postpaid Accounts

The billing day can be configured for each subscriber. Can be weekly or monthly.
A job called [invoicing](https://github.com/connexo/switch_tools/tree/master/src/jobs) will run every hour checking if the current time match with the billing day of the subscriber of every organization.

* If match, an invoice will be created for those subscribers.   
* If send_billing_alerts organization flag is ON, an email will be sent to the organization with the list of subscribers that receive an invoice.  
* If invoice_automation organization flag is ON, an email will be sent to the subscriber notifying that an invoice was created for him and, the subscriber can view details online login in your connexo account.   


### Calculating the next invoice date
