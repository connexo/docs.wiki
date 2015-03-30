## Postpaid Accounts

The billing day must be configured for each subscriber. It can be: weekly or monthly.
A job called [invoicing](https://github.com/connexo/switch_tools/tree/master/src/jobs) will run every hour checking if the current time match with the billing day of the subscriber of every organization.

* If match, an invoice will be created for those subscribers.   

* If send_billing_alerts organization flag is ON, an email will be sent to the organization with the list of subscribers that receive an invoice.  

* If invoice_automation organization flag is ON, an email will be sent to the subscriber notifying that an invoice was created for him and, the subscriber can view details online login in your connexo account. If the flag is OFF, the invoice will be generated but any notification email will be sent to the subscriber.     


## Calculating the next invoice date

* Se toma el `to` del último invoice como `from` del próximo invoice.  
  
* Desde el `from` contamos hasta el próximo cierre, según billing day configurado para el subscriber (weekly, monthly).  

## FAQ

* **Qué pasa si el subscriber no tiene ningún invoice creado?**  
Si el subscriber no tiene ningún invoice, se toma, como `from` del próximo invoice, la fecha de creación del primer account postpago.


* **Por qué no se toma la fecha de creación del subscriber?**    
Porque quizás el subscriber fue dado de alta mucho tiempo antes de crear su primer account postpago, eso provocaría que el primer invoice del subscriber tenga un periodo mayor a una semana o un mes. Por ejemplo, doy de alta un subscriber el mes de Marzo de 2015 y contrata un account postpago el mes de Julio de 2015, el periodo del primer invoice seria: 01-marzo a 01-julio del 2015.      

* **Por qué no calcular desde hoy, un mes o una semana para atrás?**  
Porque corremos el riesgo de perder invoices. Por ejemplo, en el caso de que el job un día no corra por algún problema operativo.

* **Qué pasa cuando deshabilitamos un subscriber o un account postpago?**
Problema: Como la fecha del próximo invoice se calcula en base al último invoice generado, puede occurrir lo siguiente: Si no tomamos en cuenta, cuando corre el job, los subscribers o accounts deshabilitados, y los habilitamos luego de un tiempo, el primer invoice del subscriber va a tener un periodo mayor a una semana o un mes.