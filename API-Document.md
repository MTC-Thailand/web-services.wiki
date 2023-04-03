# API Document

## Base URL

```
BASE_URL=https://mtc-webservices.herokuapp.com
```
# Get credentials

A user must contact the administrator and request a client ID and secret for his/her access.


# Acquire an access token

|API name|Login|
|---------|---------|
|Method|POST|
|URL|```{BASE_URL}/api/auth/login```|

|Request parameters|Data type|Required|Description|
|-------|-------------|-----------|-------------|
|Header|
|Content type| application/json|||
|Request body|
|client_id|String|Yes||
|client_secret|String|Yes||
|Response|
|access_token|String||A short-lived token for accessing a protected endpoint|
|refresh_token|String||Used for getting a new access token|

# Acquire a refreshed access token

|API name|Refresh|
|---------|---------|
|Method|POST|
|URL|```{BASE_URL}/api/auth/refresh```|

|Request parameters|Data type|Required|Description|
|-------|-------------|-----------|-------------|
|Header|
|Content type| application/json|||
|Authorization|String|Yes|Bearer {refresh_token}|
|Response|
|access_token|String||

## Get CMTE Score

# Acquire a refreshed access token

|API name|Refresh|
|---------|---------|
|Method|GET|
|URL|```{BASE_URL}/api/members/<member_id>/cmte/scores```|

|Request parameters|Data type|Required|Description|
|-------|-------------|-----------|-------------|
|Header|
|Content type| application/json|||
|Authorization|String|Yes|Bearer {refresh_token}|
|member_id|String|Yes||
|type|String|No|'total' for all scores and 'valid' for only valid scores: default='valid'|
|Response|
|scores|JSON||

