# sfdc-framework
HTTP based framework to work with Salesforce on IBM webMethods Cloud
These are a set of flow services to work with Salesforce - query, create, createMultiple, upsert, upsertMultiple, updare & composite graph
In your project import the parameters needed as a configuration data with name - SFDCOAuthDetails. Reference file is attached, update the values before import
  Refresh_Token - Refresh token value
  Authorization - It's oAuth Client ID & Client Secret in format CLIENT_ID:CLIENT_SECRET
  Instance_URL - Your salesforce instance URL, e.g: https://YourInstanceName.sandbox.my.salesforce.com
Create a http account under connectors. You can give any dummy URL & save. 
Import the flow services as-is & start using them in your project. In each service map the dummy http account where http service is being called.
You can implement similar framework for IBM webMethods On-Prem

# Background
If you've integrated Salesforce with IBM webMethods, you've almost certainly used CloudStreams — the built-in adapter that gives you template-based operations for query, create, update, upsert and composite graph etc calls against Salesforce, complete with connection pooling and a standardized input/output structure. It's a great starting point. But it has one structural limitation that eventually catches up with every long-running integration program: it lags behind Salesforce's own release cadence.
At the time of writing, CloudStreams ships support for Salesforce API v60.0. Salesforce itself is already on v67.0. That gap isn't just a version number — some newer sObjects and fields are only exposed through the more recent API versions, which means there are things CloudStreams simply cannot reach yet. For teams that can't wait for the next CloudStreams release, an alternate approach is needed. This is the framework I built to close that gap.
