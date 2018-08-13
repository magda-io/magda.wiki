![](https://lh3.googleusercontent.com/nTXaszgjUWzOv_jsAh9QvTra-IY1jjgjufw3XlmhF3TkLGE3fN2TmFhghPSAQf1bW1oRt-TbJ4guSWbHBklU5U0dCvdXlGMiTkMVZDQRVCh0Gd1CmMKWvEbf-BjladIDS0VA9_9miVXzX6v8mJXDLIm3O3fWI1AxlJuIkXdOmJOYghoRUKR6250OJa6th9SV7DO5pXrJj4xhS2twbKMdMc1mSq5reFFufm5sd1ixcYyMo1lqIJ9LbPGXup-m9smljYBGHKLmzVChK90nzAlWRTWJ_LGAAlCw_RBlHTHG-JOwZX7a35EiXNlCxsvDyyKXmF588qkvqrqoEVy9AdSwfC_Vf6yBdbCo2KhS7x-3KMWfrj-YSEocoAOSt8BP-7FHbt8EDflgmdNYCFXRxZndPlQSSJI7asEdCzqpbo-bhMubCQTXE4wN-JjSzI-pMjcq5OleiDDtUd13uocnqPXRuaUucukhi12Vp4oFwlwxM9REnniX-K1eJSKmz8sOlMKCXidB45seByy3sCkY492jPbHhDJGuDcRS2cAplUEE_U7kl0jc4wThR5nV3De3RdQt1k-_qmaP80KLTWWnajU2V3b4ZluAcKfNbj01mWY=w1804-h1352-no)

** Summary **
- The admin ui will essentially be a rich editor for the helm configuration - when an operation takes place (e.g. add a connector), it will generate helm config and then pass it to helm.
- The admin ui will allow you to download a helm config that can be passed into helm so that you can use the command line to configure it if you want.
- It will also have a database, but this won't be for storing live configuration, it'll be for:
    - Storing stuff that enhances the UI - e.g. the configuration of an enhancer that you want to turn off but not delete
    - Possibly keeping a version history of every configuration change to the system, although helm already does this to some extent so it might not really be necessary
- There will be a content (CMS) api/db that's entirely separate and never touches helm
- The functionality for this should be integrated into the main ui if possible

** Assumptions **
- Helm offers an API that's actually possible to use from inside the cluster like kubernetes does