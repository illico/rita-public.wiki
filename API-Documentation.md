The Rita API requires a cookie-aware stateful client able to submit standard HTTP forms and parse the JSON data returned.  The Python "Requests":http://www.python-requests.org/en/latest/ library meets these requirements.  The default transfer encoding is @UTF-8@.


h2. Call Summary

* "Authenticate":#authenticate
  @POST@ @https://rita.illicohodes.com/account/authenticate@
* "Search Records":#record-search
  @GET@ @https://rita.illicohodes.com/object/index.json@
  @GET@ @https://rita.illicohodes.com/object/index.html@
* "Create Record":#create-record
  @POST@ @https://rita.illicohodes.com/<object>/@
* "Retrieve Single Result":#load-record
  @GET@ @https://rita.illicohodes.com/<object>/<identifier>.json@
* "Update Single Result":#update-record
  @POST@ @https://rita.illicohodes.com/<object>/<identifier>@
* "Review":#review-distribution and "Confirm Distribution":#confirm-distribution
  @GET@ @https://rita.illicohodes.com/job/<identifier>/distribute@
  @POST@ @https://rita.illicohodes.com/job/<identifier>/distribute@

In the endpoint URLs, @identifier@ is the ID or slug of an object instance, @object@ represents one of the following:

* @job@
* @company@
* @source@


h2(#authenticate). Getting Started

The first request in a given API session is required to authenticate your application for the duration of the session.  Perform an HTTP @POST@ to the following URL:

bq. @https://rita.illicohodes.com/account/authenticate@

Submit the following @application/x-www-form-urlencoded@ data in the body of the @POST@:

* @identity@ — the username or e-mail address associated with your application
* @password@ — the password for the account

For the duration of the session (or until re-authenticated) operations will behave from the security perspective of the authenticated user.

h5. Success Message

<pre><code>{"success": true, "message": "..."}</code></pre>

h5. Failure Message

<pre><code>{"success": false, "reason": "invalid", "message": "..."}</code></pre>


h2. Basic API Calls

h3. Change Language

<dl><dt>Method</dt><dd><code>POST</code><dt>URL</dt><dd><code>https://rita.illicohodes.com/lang/language</code></dd>

Where @language@ is one of:

* @en@ — English
* @fr@ — French

When called within the context of an authenticated session this call will update the account's default language selection.

May be called prior to authentication, however the active language will be reset to the account default language during authentication.  This makes this API call primarily useful to get API messages back in the language of your choice during early request configuration.  Alternatively, you can supply a properly formatted @Accept-Language@ HTTP header to define the language to use before authenticating.

h5. Success Message

<pre><code>{"success": true, "message": "..."}</code></pre>

h5. Failure Message

<pre><code>{"success": false, "reason": "invalid", "message": "..."}</code></pre>



h2. Record Interface

*Note:* These calls require an authenticated session.

h3(#record-search). Search Records

<dl><dt>Method</dt><dd><code>GET</code><dt>URL</dt><dd><code>https://rita.illicohodes.com/object/index.format</code></dd>

Where @object@ is the name of a data class (i.e. @job@ or @source@) and @format@ is one of:

* @json@ — return the page of results as a JSON object
* @html@ — return the page of results as an HTML @<tbody>@ fragment

h5. Global Arguments

* @q@ — quick search text; optional
* @p@ — the page to fetch; default is @1@
* @limit@ — the number of records to return per page; default is @10@, maximum @100@
* @order@ — the name of a field to order the results by, prefix with @-@ to reverse; optional
* @omit@ — comma-separated list of fields to not include in the results.  May be “count”, “query”, “results” or any combination thereof.  Useful for getting the counts without needing all of the results actually returned.

Each object type may specify additional arguments used to filter the results.

h5. JSON Sample

<pre><code>{
    "success": true,
    "count": {"results": 1000, "pages": 100},
    "query": {
            "page": 1,
            "search": null,
            "limit": null,
            "order": ["creator", "title.en"]
        },
    "records": [
        ...
    ]
}</code></pre>

If no results were found, or you have requested an invalid page number or an invalid query, @success@ will be @false@ and a @message@ key will be added describing the problem.  The information provided by a record search tends to be minimal, usually the identifier in combination with the values normally shown in the web interface’s result table.  To retrieve additional information, @GET@ single results.

h5. HTML Fragment Sample

<pre><code><tbody data-base="https://rita.illicohodes.com/job/" data-page="1" data-pages="100" data-count="1000">
    <tr data-id="52ff2426f692b3099ca5df00" data-url="https://rita.illicohodes.com/job/52ff2426f692b3099ca5df00/">
        ...
    </tr>
    ....
</tbody></code></pre>




h3(#create-record). Create Record

<dl><dt>Method</dt><dd><code>POST</code><dt>URL</dt><dd><code>https://rita.illicohodes.com/object/</code></dd>

Where @object@ is the name of a data class (i.e. @job@ or @source@).

The format of the data supplied to this API call follows the "Canonical Structured Data" formatting process, with the exact data structures defined by the class of object you are attempting to create and account permissions.

h5. Sample Return Values

<pre><code>{
    "success": true,
    "identifier": "objectid",
}</code></pre>

<pre><code>{
    "success": false,
    "status": "duplicate",
    "message": "..."
}</code></pre>


h3(#load-record). Retrieve Single Result

<dl><dt>Method</dt><dd><code>GET</code><dt>URL</dt><dd><code>https://rita.illicohodes.com/object/identifier.format</code></dd>

Where @object@ is the name of a data class (i.e. @job@ or @source@), @identifier@ is the unique ID of the record you wish to retrieve, and @format@ is one of:

* @json@
* @yaml@
* @bencode@

The return value will be your record in the desired format.  If the record can not be found you will be returned a 404 error.  If you are not authorized to view that record, you a 403 error will be returned.


h3(#update-record). Update Single Result

<dl><dt>Method</dt><dd><code>POST</code><dt>URL</dt><dd><code>https://rita.illicohodes.com/object/identifier</code></dd>

Where @object@ is the name of a data class (i.e. @job@ or @source@) and @identifier@ is the unique identifier for the record you wish to modify.

The format of the data supplied to this API call follows the "Canonical Structured Data" formatting process, with the exact data structures defined by the class of object you are attempting to create and account permissions.

Only specify values you wish to update.

You may define an “expectation” which must hold true for the update to succeed.  In this way you can be guaranteed an update will only happen, for example, if no other updates had run in parallel.  To do this, add a query string parameter of the form @expect.<field>=value@.  Using @expect.title.en=Bad%20test%20title.@ with the above would ensure that you only update the title if it’s still the title you expect.  If a record with the given slug does not exist you will be returned a 404.  Updates return one of the following:

pre. {“success”: true, “status”: “updated”}
{“success”: false, “status": “expectation-failed”, “expect”: { <failing expectation> } }
{“success”: false, “status”: “unknown-field”, “field”: “<failing field>"}

No way is provided to perform bulk updates across an entire result set.

h5. Sample Return Values

<pre><code>{
    "success": true,
    "identifier": "objectid",
}</code></pre>

<pre><code>{
    "success": false,
    "status": "validation",
    "message": "...",
    "fields": { ... }
}</code></pre>


h2. Distribution

*Please Note:* This group of API calls is currently under development and will not respond.  This documentation section contains the planned sateless distribution API.

h3(#review-distribution). Review Distribution

<dl><dt>Method</dt><dd><code>POST</code><dt>URL</dt><dd><code>https://rita.illicohodes.com/job/identifier/review</code></dd>

Where @identifier@ is the ID of the Job record you wish to distribute.

h4. Arguments

* @company@ — the company to invoice; defaults to the company referenced by the job
* @job@ — the identifier of the Job record you wish to distribute
* @source@ — the identifier of a source you wish to distribute to; may be specified multiple times

h4. Return Value

<pre><code>{
    "success": true,
    "quote": { ... }
}</code></pre>

Where the value of @quote@ is a populated, but un-saved Invoice instance.


h3(#confirm-distribution). Confirm Distribution

<dl><dt>Method</dt><dd><code>POST</code><dt>URL</dt><dd><code>https://rita.illicohodes.com/job/identifier/distribute</code></dd>

Where @identifier@ is the ID of the Job record you wish to distribute.

h4. Arguments

Confirming distribution uses the same arguments as reviewing the distribution with the addition of the following:

* @reviewer@ — an e-mail address which will be asked to confirm the posting; may be specified multiple times
* @cc@ — an e-mail address to copy the final invoice to; may be specified multiple times
* @notes@ — any additional notes for this order, i.e. additional print sources, copywriting/translation notes, etc.

h4. Return Value

<pre><code>{
    "success": true,
    "invoice": { ... }
}</code></pre>

Where the value of @invoice@ is the populated Invoice instance you get with the same arguments to @review@, saved.
