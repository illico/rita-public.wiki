Individual integrations may be given the ability to generate time-limited Single Sign-On (SSO) links for directing the user at the platform. Generally, each integration will only be able to generate valid links for users authorized for that integration.  (Being provided the ability to generate SSO links does not permit SSO as any user.)  Each link is independently signed by the requesting application, requiring no coordination (API calls) with RITA itself.

An example implementation of link generation is available in the [command-line API example](https://gist.github.com/amcgregor/131c421b494d962b170d280d9c9de330#file-rita-py-L120-L138).  Notice how the data for signing is prepared in the `canon` variable and how the final URL is constructed.

SSO links take the form:

    $BASE/sso/$UID/$SIG?date=$DT

Where:

* `$BASE` represents the endpoint base, e.g. one of: (replacing $NAME with the "short name" of your integration, e.g. `cvm`, `technomedia`, …)
   
   Production: `https://rita.illicohodes.com/integration/$NAME`  
   Staging: `https://rita-stage.illicohodes.com/integration/$NAME`

* `$UID` represents the BSON ObjectId for the target user.

* `$DT` represents the date and time of the signature operation with the format `%Y-%m-%d-%H-%M`, e.g.: `2017-02-03-18-46`.

A full example SSO link would be:

    http://rita-stage.illicohodes.com/integration/technomedia/sso/582386f92ced1814979eabc5/061e3c557a76f7304d82b4a6c0c2942ea14b4bfc938fa62f6670ac21990b0cf3?date=2017-02-03-18-46

Visiting the above link (which was generated more than a year ago) will, as expected, not succeed.


### Optional Parameters

Beyond the `date` parameter required for validation of the signature, there are several additional options available:

* `job` — You may provide the BSON ObjectId of a job to pre-select for distribution.

* `lang` — You may additionally specify the two-character ISO language code to preferentially utilize, e.g. `en` or `fr`.

* `destination` — A target page other than the dashboard may be chosen, based on the "areas" within the application.  Allowable choices are:
   * `None` (literally none specified) — default destination for the user.  Depending on the presence of a `chromeless` feature flag from the user account or organization the user is associated with, this will default to either the Dashboard (no flag) or minimal source logo selection (with flag) which assumes a job is also provided for selection.
   * `dashboard` — Always deposit the user on their dashboard.
   * `source` — Deposit the user within the source selection listing.
   * `service` — Deposit the user within the service selection listing.
   * `invoice` — Deposit the user in the listing of their invoices.
   * `package` — Deposit the user in their package listing.