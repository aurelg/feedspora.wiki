All of the client types supported by FeedSpora require some sort of authentication to allow automated posting by FeedSpora.  Obviously, the first step to posting to any of these client types is to have a valid account on the associated service. The information about the authentication needed by FeedSpora and other useful client-specific information is detailed in the sections below:
* [Facebook](https://github.com/aurelg/feedspora/wiki/Client-Notes#facebook)
* [Twitter](https://github.com/aurelg/feedspora/wiki/Client-Notes#twitter)
* [LinkedIn](https://github.com/aurelg/feedspora/wiki/Client-Notes#linkedin)
* [Diaspora](https://github.com/aurelg/feedspora/wiki/Client-Notes#diaspora)
* [WordPress](https://github.com/aurelg/feedspora/wiki/Client-Notes#wordpress)
* [Mastodon](https://github.com/aurelg/feedspora/wiki/Client-Notes#mastodon)
* [Shaarli](https://github.com/aurelg/feedspora/wiki/Client-Notes#shaarli)

# Facebook
Facebook does not allow automated posting of any content to personal pages, per the [Facebook Terms And Conditions](https://www.facebook.com/legal/terms).  Automated posting to relevant _Pages_ or _Groups_ on Facebook is still supported, however.  See Facebook's [policies for Pages, Groups, and Events](https://www.facebook.com/policies/pages_groups_events/#) for more information.

The Facebook implementation uses the [Facebook SDK](https://facebook-sdk.readthedocs.io/en/latest/). Authentication requires a token that is assigned by Facebook, which further requires definition and approval of an application.  To set up an application, you will need to access [the Facebook Developer website](https://developers.facebook.com/apps/) with your Facebook login. See [the information on Facebook access tokens](https://developers.facebook.com/docs/facebook-login/access-tokens) for more details on the _Page Access Token_ and _User Access Token_ types, and how to get them.

## Posting To A Facebook Page
* Requires a _Page Access Token_ (and the user must have the _manage_pages_ and _publish_pages_ permissions for that page)
* The [Facebook Graph API Explorer](https://developers.facebook.com/tools/explorer) can be used to generate a temporary page access token with the necessary permissions
* FeedSpora requires the page id (included in the page's URL)

## Posting To A Facebook Group
* Requires a _User Access Token_ (and the user must have the _publish_to_groups_ permissions for that group)
* Requires an approved application
* Requires the group to install the application
* FeedSpora requires the group page id (included in the group page's URL)


# Twitter
Before FeedSpora can post to your Twitter account, you will first need to register the application.  Follow the procedure below to register the application and get the necessary keys/tokens to provide to FeedSpora.
1. If you don't already have one, you will need to create an account on the Twitter Developers website at https://developer.twitter.com
2. When logged into your Twitter Developers account, access the **Apps** section of the website (currently, a pull-down under your account name in the upper right)
3. Click the _**Create an app**_ button, then provide the required information in the form presented
   * _App name_: A value of _FeedSpora-<your_Twitter_login>_ is suggested
   * _Application description_: "A bot for posting tweets from RSS/Atom feeds"
   * _Website URL_: https://github.com/aurelg/feedspora is suggested
   * _Tell us how this app will be used_: "This app will be used to post tweets from an RSS/Atom feed to my Twitter account on a periodic basis."

   No other values are needed or should be selected.  Click the _**Create**_ button to continue.
4. Review the Developer Terms, specifically the information regarding **Automation**, so you are fully aware of the expectations of how this app can/should be used on Twitter.  Click the _**Create**_ button to create the app.
5. Access the app's _Keys and tokens_ tab
   - There should already be two values under **Consumer API keys**, noted as _(API key)_ and _(API secret key)_
   - In the **Access token & access token secret** section, click the _**Create**_ button to create the _(Access token)_ and _(Access token secret)_

   The four values above need to be specified in the [FeedSpora configuration file for the _TweepyClient_ specification](https://github.com/aurelg/feedspora/wiki/Configuration-File#twitter-tweepyclient)


# LinkedIn
Start by defining an application on the [LinkedIn Developer Console](https://www.linkedin.com/developer/apps). Provide appropriate values for all required fields.

Be sure and check the permissions for both
* _r_basicprofile_ (checked by default)
* _w_share_

For the purposes of the examples below, add the **OAuth 2.0 Authorized Redirect URLs** as _https://www.example.com/auth/linkedin_.

Once the application has been created, values for both **Client ID** and **Client Secret** will be displayed.  These values will be used in the steps below.

The first step is to get an authorization code.  Do this by using a web browser to access the URL:
`https://www.linkedin.com/oauth/v2/authorization?response_type=code&client_id=apps_client_id&redirect_uri=https%3A%2F%2Fwww.example.com%2Fauth%2Flinkedin&state=987654321`, making sure to replace _apps_client_id_ with your application's **Client ID** value.  This will respond by presenting a screen where the application's request to access your LinkedIn profile can be accepted (or rejected). Once accepted, the browser is then redirected to the _https://www.example.com/auth/linkedin_ URL, with additional parameters in the URL.  Use the value of the _code_ parameter in the command below.

Finally, to get an access token from the authorization code, execute the command below on the command line, being sure to replace _authorization_code_from_URL_redirect_ with the _code_ value from the browser redirect command above, _apps_client_id_ with your application's **Client ID**, and _apps_client_secret_ with your application's **Client Secret**.

`curl -X POST --http1.1 "https://www.linkedin.com/oauth/v2/accessToken" --cookie "X-Csrf-Token: 987654321" -d "grant_type=authorization_code&code=authorization_code_from_URL_redirect&redirect_uri=https%3A%2F%2Fwww.example.com%2Fauth%2Flinkedin&client_id=apps_client_id&client_secret=apps_client_secret" -H "Content-Type: application/x-www-form-urlencoded"`

This command will produce a JSON response including the `access_token` value required by FeedSpora.  Note that this access token has a limited lifetime and will need to be updated periodically.

Refer to [the full LinkedIn authentication procedure](https://developer.linkedin.com/docs/oauth2#) for more details.


# Diaspora
- [The diaspora* project](https://diasporafoundation.org/)

# WordPress
The WordPress implementation applies to blogs hosted either at WordPress.com or at custom websites (via contributions from WordPress.org), and uses the [WordPress XML-RPC API](https://codex.wordpress.org/XML-RPC_WordPress_API).


# Mastodon
The Mastodon client is supported via the [Mastodon.py library](https://mastodonpy.readthedocs.io/en/latest/#). Like many of the other clients supported by FeedSpora, Mastodon also requires registration of the FeedSpora client.  This is easily accomplished by editing and executing two Python scripts that can be found in the `...client_extras/Mastodon` sub-directory of the FeedSpora installation directory:
1. Edit the `1_register_app.py` file and change the value of `api_base_url` to the value of your Mastodon instance.
2. Execute the modified file by running the command `python 1_register_app.py` (this will create a file named `feedspora_clientcred.secret`)
3. Edit the `2_app_login.py` file and change the value of
   - `api_base_url` to the value of your Mastodon instance (the same value as in step 1 above),
   - the value of _my_login_email@example.com_ to the email address you use to log in to your Mastodon instance, and
   - the value of _incrediblygoodpassword_ to the password you use to log in to your Mastodon instance
4. Execute the modified file by running the command `python 2_app_login.py` (this will create a file named `feedspora_usercred.secret`)
5. The two files that are produced from the above will contain the values you should use in your `feedspora.yml` configuration file for your Mastodon client credentials:
   * for `client_id`, use the value from the first line in the produced `feedspora_clientcred.secret` file
   * for `client_secret`, use the value from the second line in the produced `feedspora_clientcred.secret` file
   * for `access_token`, use the value in the produced `feedspora_usercred.secret` file

# Shaarli
- [Shaarli documentation](https://shaarli.readthedocs.io/en/latest/)