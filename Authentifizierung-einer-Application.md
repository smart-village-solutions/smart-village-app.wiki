Every service that wants to exchange data with the MainAppServer must be registered as an application with the MainAppServer.
An exception to this is (for now) the JSON2GraphQL Converter. This service simply forwards requests, including the authentication headers.

## Step 1 - Registering with the MainAppServer (https://server.bad-belzig.smart-village.app/)
New access credentials for the MainAppServer are issued via `support@smart-village.app` .

The access credentials of the initial admin account are stored encrypted in the credentials.

`rails credentials:edit`

The key for the credentials is located in 1Password.

With the user data, one then logs in at `https://server.bad-belzig.smart-village.app/users/sign_in`

## Step 2 - Creating an Application (https://server.bad-belzig.smart-village.app/)
On the page https://server.bad-belzig.smart-village.app/oauth/applications, all applications for this user are listed. A new app is created via the "New Application" button.

Fields to be filled in here are the **Name**, which should represent a unique designation of the used app, and the **Redirect URI**.
The Redirect URI is the web address to which one should be redirected upon authorizing the app.

In the case of your own converter, this would be an endpoint under `oauth/confirm_access`.
For example, https://tmb.bad-belzig.smart-village.app/oauth/confirm_access

To this address, an OAuth `authorization_code` will later be sent as a URL parameter `code`.

After saving the application, you will be taken to a detail page of this application. Here, two pieces of information are important: **Application UID** and **Secret**

These two values are necessary for mapping your own application to the MainServer and should be stored in your app. In the case of the Smart-Village-Service-Apps, these data are stored in the Rails Credentials `rails credentials:edit --environment production`

## Step 3 - Authorizing the Application (https://server.bad-belzig.smart-village.app/)

To approve a previously created application, it must be authorized.

A prerequisite for this is that a service is listening at the target URL, which can then continue the OAuth process!

For this purpose, on the MainServer, go through the overview of all applications `/oauth/applications` to the URL of an individual application (e.g., https://server.bad-belzig.smart-village.app/oauth/applications/1) and click on the button **Authorize** at the bottom.

## Step 4 - Authorization Code and Storing the Refresh Token in the Service

From step 3, it follows that a request is sent to the previously defined Redirect URI. This request contains a parameter `code` which typically includes the `authorization_code`. In external applications, this code can then be used once to obtain a `refresh_token` and an `access_token`, as in a regular OAuth procedure.

Here is described in more detail how this procedure is mapped in the Smart-Village-Service-Apps, and what might need to be considered here. Here using the example of the RSS Importer (https://rss-importer.bad-belzig.smart-village.app/)

In the service Rails apps, there is currently only one place where access data is stored, as so far each service app communicates with exactly one MainServer.

The information obtained from step 2 when creating the application must be stored in the app's credentials: `rails credentials:edit --environment production`

There are 2 entries here: `auth_server[:key]` and `auth_server[:secret]` which must be set according to `Application UID` and `Secret` of the Main-Server Application.

In the service Rails apps, there is also a controller `oauth_controller` with an action `confirm_access`.
This can be accessed via the route "oauth/confirm_access" and expects either a :get or a :post request.

In this controller, the auth process is initially started with `Authentication.new.load_access_tokens(code: params[:code], grant_type: "authorization_code")`.

In this auth process, a request is sent to the AuthServer. The URL of the Auth-Server is also configured in the credentials `rails credentials:edit --environment production` and should be set to "https://server.bad-belzig.smart-village.app/".

## Step 5 - Load Access Token and Load the DataProvider

By starting the auth process in step 4 with `Authentication.new.load_access_tokens()`, an `access_token` and a `refresh_token` are obtained from the Auth-Server. The `refresh_token` is always used first to get a fresh `access_token` from the server. The actual request to the server is then always done with the `access_token`, which has a validity of about 10 minutes.

The helper method `Authentication.new.access_token` takes over this function and always returns a valid `access_token`

In addition to the AuthHeader, a DataProvider should be sent with each transmission to the MainServer. The data for this is managed on the MainServer and can be retrieved via the endpoint "/data_provider". An example for this can be found here: `Importer.new.load_user_data`

## Step 6 - Sending a Request to the MainAppServer with DataProvider (or JSON2GraphQL Converter)

Subsequently, the data can be sent to the MainServer. An example of this can be seen here: `Importer.new.send_json_to_server`

## Repeating Steps 5 and 6 According to OAuth2 Specification
To send further data to the server, now only steps 5 and 6 need to be repeated in the app.
