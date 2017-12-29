# Very simple end-to-end asset service example

This fork of the predix-webapp-starter is a very simple setup to get and post asset information to the Predix asset service.
Asset information will be displayed directly (not using predix-ui components).

The page has two sections to perform get and post requests.

## GET Requests

![](./img/get_engine.png)

_To display engine examples run the "Create Engine Classification (Example)" in the Predix Toolkit_

You can change the url to display any other asset type stored in your asset-service instance or add an id to display a specific engine.

![](./img/get_engine_id.png)

## POST Requests

Before creating a new engine make sure it does not exist.

![](./img/get_nothing.png)

Than describe the new object in the POST request body
![](./img/post_sublightdrive.png)

and run the GET request again

![](./img/get_sublightdrive.png)