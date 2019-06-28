# Welcome to the Okta---Legacy-Events wiki!


## Instructions:

1. Input an _API token_ created in your org.

2. Considering the format for subdomain / domain as being: <tenant>.<okta*>.com<br>
_=> Input a domain;_<br>
_=> Then, input a subdomain;_

3. Now, keeping in mind the format for date is yyyy-mm-dd,<br>
_=> Input a Starting date;_<br>
_=> Input an Ending Date;_

4. Input the _legacy event_ you want events outputted for. Examples:
_=> app.user_management.grouppush.mapping.created;<br>_
_=> app.user_management.grouppush.updated;<br>_
_=> app.admin.sso.login.success;<br>_
_=> core.user.factor.attempt_success;<br>_
_=> core.user_auth.login_failed;<br>_
_=> app.generic.import.started;<br>_
_=> app.office365.api.sync.heartbeat.sent_

5. Input the _nr. of events_ you want displayed.

6. Input the order used to display the output.<br>
_=> Descending => (Type "1")_
_=> Ascending => (Type "2")_

Note: Any other value will still result in displaying the events, but in an ASCENDING order.

7. Select which info. you want displayed:<br>
_=> RAW form => Type "1" => All the API's response content, not formatted._<br>
_=> Detailed Form => Type "2" => All the API's response content, formatted._<br>
_=> Main Aspects => "3" => Parts of the API's response content, formatted._

8. Program will then auto-re-run, but not ask you again about the _domain_, _subdomain_, it will re-run from the step 3 onwards.
