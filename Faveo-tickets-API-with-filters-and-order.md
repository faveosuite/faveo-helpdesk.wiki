

**Description** :
This API can be used for getting and filtering ticket. This api can replace all other APIs used for getting inbox, closed, answered, unassigned tickets etc.


2. **URL**: api/v2/helpdesk/tickets


**Parameters** :

Name| Data Type| Required/Optional|Description
--- | --- | --- | ---
*api_key* | *String* | *Optional* | *An alphanumeric code that can be used to authenticate your API calls*
*token* | *String* | *Required* | *token generated for a user*
*api* | *Integer* | *Required* | *0 or 1*
*show* | *String* | *Required* | *Available values for show : <Br/>inbox<Br/>mytickets<Br/>trash<Br/>followup<Br/>overdue<Br/>approval<Br/>closed*
*departments* | *Array of comma separated string values* | *Required* | *Must pass default value: All Or name of departments*
*order* | *String* | *Optional* | *ASC/DESC*
*sort-by* | *String* | *Optional* | *Available values for sort-by : <Br/>id<Br/>ticket_title<Br/>ticket_number<Br/>priority<Br/>updated_at<Br/>created_at<Br/>due*
*status* | *Array of comma separated string values* | *Optional* | *Name of status*
*types* | *Array of comma separated string values* | *Optional* | *Name of types*
*tags* | *Array of comma separated string values* | *Optional* | *Name of tags*
*labels* | *Array of comma separated string values* | *Optional* | *Name of labels*
*sla* | *Array of comma separated string values* | *Optional* | *Name of SLA*
*source* | *Array of comma separated string values* | *Optional* | *Name of source*
*assigned* | *Integer 0 or 1* | *Optional* | *0 for unassigned and 1 for assigned tickets*
*assigned-to* | *Array of comma separated string values* | *Optional* | *Email/Username of agents or Name of Teams. ‘a-’ and ‘t-’ must be used as prefix with value of agents and teams respectively.*
*created-by* | *Array of comma separated string values* | *Optional* | *email/username of the client. Each value must have ‘a-’ as a prefix*
*priority* | *Array of comma separated string values* | *Optional* | *Name of priority*
*ticket-number* | *Array of comma separated string values* | *Optional* | *Unique Id/Number of tickets*
*created* | *String* | *Optional* | *Available values for sort-by :<Br/>5-minutes<Br/>10-minutes<Br/>15-minutes<Br/>30-minutes<Br/>1-hour<Br/>4-hours<Br/>8-hours<Br/>12-hours<Br/>24-hours<Br/>15-days<Br/>30-days<Br/>this-week<Br/>last-weekthis-month<Br/>last-month<Br/>last-2-months<Br/>last-3-months<Br/>last-6-months<Br/>this-year<Br/>last-year<Br/>today<Br/>yesterday<Br/>any-time<Br/>tomorrow<Br/>next-hour<Br/>next-4-hours<Br/>next-8-hours<Br/>next-12-hours*
*updated* | *String* | *Optional* | *Available values for sort-by :<Br/>5-minutes<Br/>10-minutes<Br/>15-minutes<Br/>30-minutes<Br/>1-hour<Br/>4-hours<Br/>8-hours<Br/>12-hours<Br/>24-hours<Br/>15-days<Br/>30-days<Br/>this-week<Br/>last-weekthis-month<Br/>last-month<Br/>last-2-months<Br/>last-3-months<Br/>last-6-months<Br/>this-year<Br/>last-year<Br/>today<Br/>yesterday<Br/>any-time<Br/>tomorrow<Br/>next-hour<Br/>next-4-hours<Br/>next-8-hours<Br/>next-12-hours*
*due-on* | *String* | *Optional* | *Available values for sort-by :<Br/>5-minutes<Br/>10-minutes<Br/>15-minutes<Br/>30-minutes<Br/>1-hour<Br/>4-hours<Br/>8-hours<Br/>12-hours<Br/>24-hours<Br/>15-days<Br/>30-days<Br/>this-week<Br/>last-weekthis-month<Br/>last-month<Br/>last-2-months<Br/>last-3-months<Br/>last-6-months<Br/>this-year<Br/>last-year<Br/>today<Br/>yesterday<Br/>any-time<Br/>tomorrow<Br/>next-hour<Br/>next-4-hours<Br/>next-8-hours<Br/>next-12-hours*
*last-response-by* | *String* | *Optional* | *Available Values ‘Clients’ or ‘Agent’*
