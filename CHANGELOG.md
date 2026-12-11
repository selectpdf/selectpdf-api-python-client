### 1.7.0
* API base URL setting: every endpoint is built from one base URL. Set it per client (setApiBaseUrl, or the new optional baseUrl constructor argument, e.g. HtmlToPdfClient(apiKey, baseUrl)), for all clients (selectpdf.setGlobalApiBaseUrl) or with the SELECTPDF_API_BASE_URL environment variable. A base URL set in code takes precedence over the environment variable. getApiBaseUrl() returns the base URL in use.
* The default base URL is unchanged (https://selectpdf.com), so nothing changes for code that does not set it.
* Endpoints set with setApiEndpoint, setApiAsyncEndpoint or setApiWebElementsEndpoint still take precedence over the base URL.

### 1.6.0
Brings the Python client to feature parity with the .NET client 1.6.0. The Python client skipped 1.5.0, so this release also contains the 1.5.0 features.

From 1.5.0:
* Keyless demo mode: HtmlToPdfClient() / HtmlToPdfClient("") / HtmlToPdfClient("demo") targets https://selectpdf.com/api2/convert/demo/ (watermarked, 5-page cap, Chromium engine). isDemoMode(), isDemoResponse().
* setUserPassword, setOwnerPassword, the async conversions and getWebElements raise DemoUnsupportedException in demo mode, before any request is sent.
* Typed demo exceptions built from the demo endpoint JSON error bodies: DemoRateLimitException (statusCode, reason, retryAfter, upgradeUrl, responseBody), DemoSafetyException (statusCode, field, reason, responseBody), DemoUnsupportedException (statusCode, field, upgradeUrl, responseBody). All derive from ApiException.
* Response telemetry on every client: getCreditsTotal(), getCreditsRemaining(), getMode(), getExecutionMode(); getClampedFields() / wasClamped() and getDroppedFields() / wasAnyFieldDropped() on HtmlToPdfClient.
* RenderingEngine.Chromium.

New in 1.6.0:
* InvoiceClient for ZUGFeRD / Factur-X hybrid electronic invoices (POST /api2/invoice/): setInvoiceXmlFile, setInvoiceXml (bytes or string), setZugferdProfile, setZugferdRelationship, setZugferdSchema, and createFromUrl / createFromHtmlString / createFromHtmlStringWithBaseUrl with ToStream, ToFile and Async variants. The carrier defaults to PDF/A-3A; an API key is required.
* Accessible PDF and PDF standards on HtmlToPdfClient: setTagged, setPdfStandard, setDocumentLanguage.
* setWebPageFixedSize, setAuthUsername, setAuthPassword on HtmlToPdfClient.
* New constants: PdfStandard, ZugferdProfile, ZugferdRelationship, ZugferdSchema.
* setPageSize accepts A0, A6, A7 and A8 (the PageSize constants already existed).
* The page count and job id are read from the X-SelectPdf-Pages / X-SelectPdf-Job-Id response headers; getNumberOfPages() now returns an int.
* Error responses are always reported as text (the multipart/form-data path used to return the raw bytes of the error body).
* New samples: accessible-pdf.py, electronic-invoice.py, async-conversion.py, web-elements.py; the existing samples print the response telemetry.

### 1.4.0
* Pdf Merge Client, Pdf To Text Client
