# sso-session-api

This microservice is part of the SSO journey between the API platform and the web.
An API authorised user requests SSO via sso-session-api (Web Session API), they are returned a link to sso-frontend which when requested redirects to the desired mdtp page with a valid web session cookie.

```mermaid
sequenceDiagram
autonumber
participant Client as API client
participant SSA as sso-session-api<br/>(port 9551)
participant AUTH as auth<br/>(port 8500)
participant SSO as sso<br/>(port 9974)
participant Mongo as MongoDB<br/>api_token (TTL)
participant Browser
participant FE as sso-frontend<br/>(port 9237)
participant MDTP as MDTP page<br/>(continueUrl)

    Client->>SSA: GET /web-session?continueUrl=...<br/>Authorization: Bearer token
    Note over Client,SSA: Local path shown. Via API Platform:<br/>/web-session/sso-api/web-session
    Note over SSA: ResourceClientFilter checks the caller<br/>with centralised authorisation
    SSA->>AUTH: authorise, retrieve mdtpInformation
    AUTH-->>SSA: session id
    Note over SSA,AUTH: No session id in auth: use X-Session-ID header,<br/>otherwise generate session-uuid
    opt continueUrl is absolute
        SSA->>SSO: GET /sso/domains (cached for max-age, default 60s)
        SSO-->>SSA: permitted domains (sso unavailable: 400 Invalid Continue URL)
    end
    SSA->>SSO: POST /sso/api-tokens
    SSO->>Mongo: store token
    SSO-->>SSA: Location: /sso/api-tokens/:token
    Note over SSA: Audit event api-sso-token-created
    SSA-->>Client: 200 _links.session = sso-frontend/sso/session?token=encrypted token URL
    Client->>Browser: hands over link
    Browser->>FE: GET /sso/session?token=...
    FE->>SSO: GET /sso/api-tokens/:token (decrypted URL)
    SSO->>Mongo: find token
    SSO-->>FE: bearer token, session id, continueUrl
    FE-->>Browser: 303 to continueUrl + MDTP session cookie
    Browser->>MDTP: follow redirect
    loop while the page is open
        MDTP->>FE: GET /sso/:guid/transparent.png (keep-alive)
    end
```

## Run tests
```shell
sbt clean coverage test it/test coverageReport 
```
If your build fails due to poor test coverage, *DO NOT* lower the test coverage threshold, instead inspect the generated report located here on your local repo: `/target/scala-3.3.6/scoverage-report/index.html`

| Path                                          | Methods | Description                                |
|:----------------------------------------------|:--------|:-------------------------------------------|
| /sso-api/web-session?continueUrl=:continueUrl | GET     | Returns an absolute url to the web-session |


**GET** `/sso-api/web-session?continueUrl=:continueUrl`

Requires Bearer token and Session-Id in the headers and returns a hal+json response with url _links section
that if opened in a browser will create a web session with the same access as the current api user has.


Responds with:

| Status   | Message                                                                   |
| :------: |---------------------------------------------------------------------------|
| 200      | HAL body containing the url to redeem the token                           |
| 401      | Unauthorized, no bearer token in the authorisation header, invalid BT     |

#### Example request

GET `/sso-api/web-session?continueUrl=/tax-credits/change-circumstances`

_NOTE: requires Bearer token and session id_ 

#### Example response

```
{
  "_links" : {
    "session": "http://www.tax.service.goiv.uk/sso/session?token=flurdyflurdyflurdyflurdyflurdyflurdyflurdy
  }
}
```


