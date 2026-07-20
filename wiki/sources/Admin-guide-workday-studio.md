---
title: "Admin Guide: Workday Studio"
type: source
updated: 2026-07-18
sources: ["[[raw/Admin-Guide-Workday-Studio (1).pdf]]"]
tags: [hcm, admin-guide, integrations, studio]
---

## Summary

This source (dated internally May 28, 2026, titled "Workday Studio Product Summary" despite its
filename) is the full admin/developer reference for **Workday Studio**, Workday's Eclipse-based IDE for
building custom integrations. It is the most technical of the ingested guides — most of its ~360 pages are
element-by-element XML property reference for assembly transports, components, steps, and MVEL
helper objects, rather than narrative admin guidance.

Structure: Setup Considerations → Studio Fundamentals (install, core concepts) → Integration Design
(assemblies, transports, components, steps, transform/logging/validation/encoding/other steps, assembly
modules, subassemblies, custom elements, Spring beans, Message Builder, transport bindings, Schema
Explorer, MVEL) → Studio Integration Services → CLAR/JAXB/Ivy → Integration Deployment →
Integration Configuration → Integration Launching → Integration Monitoring and Troubleshooting (Process
Monitor, Consolidated Report Viewer, AUnit testing, Web Service Tester, Assembly Debugger) → Studio
Management (preferences, updates, assembly runtime version history) → Sample Assemblies.

Scope note: Studio is one of three ways Workday supports integrations, alongside Connectors (packaged)
and EIB / Enterprise Interface Builder (no-code). Studio is the most flexible but requires a development
skillset; see [[wiki/concepts/Enterprise-Interface-Builder]] and [[wiki/entities/Connectors]] for the other two
(not yet covered by an ingested source as of this writing).

## Claims

### Setup considerations & fundamentals
- Studio is an Eclipse-based IDE, installed separately from Workday, used to build custom integrations,
  exchange bulk data, and upload integrations to Workday. (p10)
- Requires **two** JDKs: JDK 17 for Eclipse itself, JDK 8 for the Studio/assembly runtime. Apple Silicon
  needs ARM-specific builds of both. (p10-14)
- Output file limits: 1 GB compressed per file, 3 GB compressed total; Workday terminates integrations
  exceeding these. (p11, p224)
- Relevant Integration functional-area security domains: Integration Build (deploy), Integration Configure
  (edit in Workday), Integration Debug, Integration Event (launch), Integration Security (create ISU).
  (p11)
- The "Require Source Code" checkbox on Edit Tenant Setup - Integrations exposes Studio integration
  source code for debugging. (p11)
- 4 platform components: the Studio IDE, Integrations/Collections/Cloud Repository, the Workday
  application, and Cloud Runtimes. (p16)
- A **collection** can contain multiple integrations and an integration can belong to multiple collections
  (enabling reuse); only one deployed instance of a collection runs at a time — redeploy replaces the
  prior version. (p16)
- A **CLAR (Cloud Archive)** is the binary deployed to the Cloud Repository: contains assembly.xml,
  XSLT, Text Schema files, and compiled/third-party Java — but never Java source. Stored encrypted;
  sensitive values (passwords) should be configured in Workday, not hardcoded in the integration. (p16)
- Workday terminates integrations running longer than **2 hours**; developer-supplied Java generally
  can't touch the filesystem/system properties or spawn threads. (p17)
- 5-phase integration development lifecycle: Design (Studio) → Deployment (Studio→Workday, registers
  an integration system per workday-in transport) → Configuration (Workday: permissions,
  notifications) → Launching → Monitoring/Troubleshooting. (p17-18)
- The **MediationContext** object (accessed as `context` in MVEL, `mediationContext` in Java) holds the
  current MediationMessage, Variables, and Properties during assembly execution. (p18)
- An **integration system** is Workday's abstraction for security/notifications/parameters/triggers on an
  integration; deploying a Studio integration auto-registers one per workday-in transport. An
  **integration event** is created per invocation with a unique integration event ID, trackable via Process
  Monitor. (p19)

### Assemblies, transports, components (Integration Design)
- Assemblies are built in the Assembly Editor from **components** and **steps**, connected via Route
  To/Route Response To connections; Studio ships >150 Eclipse plugins under the hood. (p16, p21-23)
- **In-transports**: `workday-in` (start of a chain, listens for Workday requests, carries launch
  parameters + service definitions, synchronous) and `local-in` (subassembly entry point, synchronous,
  supports parameters/out-parameters). (p32-33)
- **Out-transports**: `workday-out-rest`, `workday-out-soap`, `local-out` (all sync); `http-out` (sync, supports
  http-basic-auth/http-custom-auth/https-properties child elements); `ftp-out`/`ftps-out`/`sftp-out`/
  `xmpp-out`/`email-out` (all async/request-only); `custom-out` (synchronicity defined by its Spring bean).
  (p33-34)
- Default response timeouts: workday-out-rest/soap = 21,600,000 ms (6 hours); http-out = 300,000 ms
  (5 min) connect / 21,600,000 ms (6 hr, pre-2025.37 assemblies) or 600,000 ms (10 min, assembly
  v2025.37+) response. (p38-44)
- `http-out` supports HTTP retry with `Retries`/`Retry Delay`, honoring a remote server's
  `Retry-After`/`RateLimit-Reset` response headers up to a 5-minute default cap. (p44)
- **Mediation components**: `async-mediation` (1 processing chain, request only), `sync-mediation` (2
  chains: request + request-response), `custom-mediation` (Spring-bean-backed, both chains), `route`
  (routing strategies + subroutes), `splitter` (splits bulk messages, signals downstream aggregators),
  `aggregator` (batches/collates messages, detects upstream splitters). (p75-79)
- Route strategies: custom/regex/mvel/xpath/round-robin/failover/all/doc-iterator/loop-strategy, each
  paired with `choose-route`/`sub-route` child elements. A route strategy loop is hard-capped at
  **200,000** total repeats (counter persists across repeated calls to the same strategy). (p79-84)
- Splitter children: custom/standard/xpath/xml-stream/json/unzip/mtable-splitter. Standard-splitter
  further breaks flat files into header/content/footer sections via regex/line-count boundary rules. (p84-90)
- Aggregator children: custom/size/time-batch-strategy plus custom/message-content/xml-message-
  content/json/zip-file/mtable-collater. (p90-96)
- **Error handling**: 3 handler types — `send-error` (standard components/steps, often reports to the
  integration event via PutIntegrationMessage), `log-error` (Log4J message + stack trace; avoid on large
  messages), `custom-error-handler` (Spring bean, complex Java logic). Handlers on a mediation
  component are **local**; handlers on the assembly itself are **global** (a failsafe if no local handler
  exists). Unhandled errors terminate the assembly as "Completed with Errors." Key controls: `Handle
  Downstream Errors` (let a local handler also catch downstream errors), `Rethrow Error` (don't clear the
  error, bubble to the next handler), `Continue After Error` = `recover` (resume at the failure point instead
  of the default response-path rewind), MVEL Condition Expressions (gate handler invocation, else logs
  `ERROR_HANDLER_SKIPPED`). (p136-140)

### Common Components (prepackaged subassemblies)
- **Ftp** subassembly is deprecated in favor of native `ftp-out`/`sftp-out` (better security, performance,
  JSCAPE compatibility). (p96-102)
- **GetEventConfigurations / GetEventDocuments / GetIntegrationEvent / GetIntegrationSystems**:
  retrieve integration event/system metadata by WID. (p102-109)
- **PagedGet** / **PagedGetLocalPaging**: implement paging logic for paged-get web service operations
  (remote vs. ESB-local paging respectively); PagedGet supports parallel per-page processing (isolated,
  read-only contexts, properties/variables don't persist across pages) with an overall timeout defaulting
  to 6 hours (max 30 hours). (p109-114)
- **PdfPrintStep**: converts custom-report data to PDF via a BIRT report design (.rptdesign). (p114-117)
- **PutIntegrationEvent** / **PutIntegrationMessage**: update integration event status / send messages to
  Workday; PutIntegrationMessage is capped at **500 calls per integration** (excess logged to file only,
  not visible on the integration event UI). (p117-122)
- **SalesforceConnector**: authenticated calls to salesforce.com. (p122-124)
- **PrismAnalytics** (renamed from **PrismConnector** in Workday 2020.09, now calling Prism REST API
  v2): sends CSV data to [[wiki/entities/Prism-Analytics]]. Setup requires registering a Prism-scoped API
  client (Client ID/Secret + a non-expiring Refresh Token from a non-ISU account with Prism table
  creation rights) and describing the source CSV as JSON (parseOptions + fields, with a required
  ordinal/name/type schema, optional `externalID` field enabling update/upsert/delete). The component
  can create/replace a table by name but can't rename an existing one. (p124-136, p361-362 sample)

### Transform, Logging, Message Manipulation, Validation, Encoding, Other steps
- **Transform steps**: `xslt` (XSLT 2.0, ≤ assembly v2017.05) and its successor `XSLT+` (XSLT 3.0
  streaming, > v2017.05); `fop` (PDF/RTF via Apache FOP); `text-excel` (Excel↔CSV); `textschema`
  (text↔XML via an authored text schema file); `wrap-soap`; `xml-to-java`/`java-to-xml` (JAXB); `json-
  transformer`; `xml-to-json`/`json-to-xml`; `xml-to-csv`/`csv-to-xml` (both streaming, low memory);
  `character-conversion`; `mtable-builder`/`mtable-writer` (tabular "mtable" object in MediationContext);
  `etv`; `xtt`. (p141-182)
- **Logging & Eventing**: `log` (Log4J to Workday) and `cloud-log` (produces a standalone HTML/CSV/
  XLSX report, max 256 MB, that must be explicitly routed elsewhere, e.g. via a store step). (p185-188)
- **Message Manipulation**: `copy`, `javascript` (Function or Script property, mutually exclusive, file
  under `ws/WSAR-INF`), `set-headers`, `write` (paired with Message Builder). (p189-196)
- **Validation**: `eval` (MVEL-only), `validate` (schema/DTD/well-formed), `validate-exp` (MVEL boolean
  expressions), `validate-xpath`. All three "validate-*" steps share a `Filter` property: default false =
  validation errors flow to component error handlers; true = the component silently discards the message
  and stops, without raising a visible error. (p196-203)
- **Encoding**: `pgp-encrypt`/`pgp-decrypt` (best practice is to use a Delivery/Retrieval Service for
  tenant-stored keys rather than local `file://` keys — Studio integrations have no direct tenant key
  access); `base64-decode`/`base64-encode`; `zip`/`unzip` (ZIP/TAR); `compress`/`decompress` (single-
  file GZIP/BZIP2 only, no archiving). PGP file naming: the plaintext filename is embedded inside the
  encrypted file itself, independent of the `.pgp` file's own name. (p203-221)
- **Other steps**: `custom` (Spring bean + Java), `set-dynamic-endpoint` (WS-Addressing), `store`
  (persists a document; 1 GB/file, 3 GB/total compressed limits — same as overall Studio output limits),
  `retrieve`, `xmldiff` (compares 2 XML documents), `enqueue-message`. (p221-234)

### Assembly Modules, Subassemblies, Custom Elements, Spring Beans, Message Builder
- **Assembly Modules**: parameterized, reusable assembly templates saved as XMI files; 6 parameter
  types (String, XMLRequest, Prompt/CRF, File, Enum, Boolean); shared via a common modules folder
  configured in preferences. (p234-237)
- **Subassemblies**: a processing chain starting with `local-in`, invoked via `local-out`; can't be deployed
  standalone (no workday-in); enables reuse (like a subroutine). (p237-238)
- **Custom Assembly Elements**: 5 types — custom-mediation, custom step, custom-out transport,
  custom-error-handler, and custom routing strategy — each backed by a Java class + Spring bean +
  assembly component config; packageable as a shareable JAR; `@Component`/`@Property` annotations
  control Palette appearance and exposed bean properties. (p238-242)
- **Spring Bean Configuration**: edited on the Assembly Editor's Beans tab; supports bean/alias/property/
  constructor-arg/ref/list/map/import elements per standard Spring XML semantics. (p242-247)
- **Message Builder**: graphical content editor for write/log/log-error elements, with a Literal Builder
  (schema/WSDL-driven XML generation, optional SOAP wrap + WS-Security header) and an XPath
  Expression Builder. (p247-253)
- **Transport Bindings** (rest-binding, wsdl-http-binding, wsdl-soap-binding) let out-transports speak
  REST/WSDL-HTTP/WSDL-SOAP; wsdl-soap-binding supports custom-policy/ws-rm/ws-security/ws-ut
  child elements for SOAP security. (p254-257)
- **Schema Explorer**: read-only WSDL/XSD viewer, sourced from local files, live Workday Web Service
  WSDLs, or custom RaaS report schemas. (p257-259)

### MVEL and helper objects
- MVEL is Studio's dynamically-typed expression language; `==` compares by value (like Java
  `.equals()`), and type coercion is aggressive enough that financial/BigDecimal arithmetic should be
  avoided in MVEL. (p259-262)
- XPath methods in MVEL (`xpath`, `xpathB`, `xpathF`) are capped at **1 million characters** with no error
  on overflow — use streaming (e.g. the write step's xml-stream element) for large messages. (p262)
- Key helper objects: `context` (MediationContext), `da` (Document Accessor — attached documents;
  the `doc-iterator` route strategy is often preferred since it handles unexpected attachment counts and
  exposes MIME type/encoding, which `da` cannot), `ftp`, `intsys` (integration system config), `lp` (launch
  parameters), `message`, `mtable`, `parts`, `props`, `spring`, `util`, `vars`, `xmldiff`. (p263-270)
- Workday explicitly discourages `MVELUtilHelper.getLatestWWSVersion()` in favor of explicit, versioned
  web service requests, for stability. (p266)

### Studio Integration Services, CLAR, JAXB, Ivy
- Workday-in transport Services tab configures: Attribute Map Service, Delivery Service, Listener
  Service (integrations with a Listener Service can't have launch parameters), Retrieval Service,
  Sequence Generator Service, Transaction Log Service, Report Service, Custom Object Service, Data
  Initialization Service, and Service Reference (reuse a service from another workday-in transport in the
  same collection). (p282-290)
- **CLAR files** package assembly collections/projects/metadata for import/export/sharing (e.g. via
  Workday Community's Contributed Solutions); require a generated manifest file before export. (p292-
  294)
- **JAXB projects** convert XML schema to Java classes for use in `java-to-xml`/`xml-to-java` steps.
  (p294-297)
- Studio supports an **Apache Ivy** plugin for managing project dependencies via `ivy.xml`. (p297-299)

### Deployment, Configuration, Launching, Monitoring, Testing
- Studio connections support Basic Auth or **OAuth 2.0**; MFA-enrolled users must use OAuth 2.0 (Basic
  Auth is incompatible with MFA) — requires registering an API client with specific scopes (including
  Implementation/Integration/System/Tenant Non-Configurable) and must NOT enable "Enforce 60
  Minute Access Token Expiry." (p299-308)
- Cloud Explorer caps at displaying **999 collections**. (p306)
- Running an integration requires membership in at least one of 3 security groups surfaced at connection
  test time: Deploy, Launch, Business Process. (p309)
- The **Consolidated Report Viewer** shows per-step timing/memory/call-count, can replay assembly
  executions, link report nodes to diagram elements, and overlay annotations directly on the diagram; its
  Profile Log uses **PST** as its time zone regardless of tenant/user time zone. (p313-319)
- **AUnit** is Studio's JUnit-based assembly test framework (`com.workday.aunit.AssemblyTestCase`),
  using annotations (`@AssemblyTest`, `@UnitTest`, `@AssertBefore`/`@AssertAfter`/
  `@AssertAfterCompletion`, `@AtComponent`) and Actions (continue_to_next, invoke, mock,
  mock_exception, terminate) to build and mock test cases. (p323-327)
- The **Web Service Tester** builds SOAP/XML requests from a WSDL/XSD (or via the Schema Explorer
  or a Request Builder wizard for Get operations), supporting WS-Security UsernameToken, an internal
  cc-authenticate session-ticket flow, Basic Auth, X.509 (keystore-alias-based), and Advanced WS-
  Security config files. (p327-333)
- The **Assembly Debugger** can inspect the MediationContext, suspend threads, and test MVEL live —
  but **cannot debug in a Production tenant**. (p334-335)

### Studio Management & Assembly Runtime Versioning
- Only one valid Studio release exists at a time (like Workday's own single-version model); never
  update the underlying Eclipse platform independently of Studio's own release cadence. (p342-343)
- Every assembly carries a `version` attribute (`year.drop-number`/week, e.g. `2016.11`, or `year.week`
  post-v27) that governs backward-compatible default behavior as Workday evolves the runtime; Studio
  warns if a collection mixes assembly versions (risk of conflicting Saxon versions / class-loading errors).
  (p343, p349)
- Notable historical default-behavior changes are logged version-by-version (e.g. v14.0 made `local-in`
  `access` default to **private** instead of public; v18.0 made `store` documents **immutable** by default
  and retroactively migrated existing assemblies to this default; 2020.09 renamed PrismConnector to
  PrismAnalytics). (p344-347)
- Saxon/XSLT version support has tracked Workday releases: <20 → Saxon 9.1/XSLT 1.0; 20-2017.05 →
  Saxon 9.4/XSLT 2.0; 2017.05+ → Saxon 9.7/XSLT 3.0 with streaming. XSLT 2.0/3.0's strong typing can
  surface new runtime errors (e.g. comparing `xs:string` to a boolean) that don't appear at compile time.
  (p349-350)
- **Sample Assemblies** (Help > Welcome > Samples) cover: Hello Cloud, Hello Workday Web Services,
  Common Usage Patterns, Assembly Debugger, Workday-In Features, Error Handling, AUnit Tests,
  FOPStep, Extract Organization Data for a Worker, PrismAnalytics, and a multi-part **Third-Party Payroll
  Interface** sample that chains a native Workday "Payroll Interface"-template integration (PayData
  Extract) into a Studio integration (PayData) via a linked Business Process step — illustrating a common
  pattern of Studio integrations consuming documents produced by native Workday integrations. (p351-
  369)

## Open questions

- The doc's title page says "Workday Studio Product Summary" while the filename says "Admin Guide" —
  unclear if this is a versioning/naming inconsistency in Workday's own doc catalog or an artifact of how
  the raw file was exported.
- **PrismAnalytics `wd.prism.component.operation` parameter**: one section of the source states
  "Replace is the only option currently supported" (p133) while a later property-reference table for the
  same parameter lists "Examples: Replace, Append" (p135) — an apparent internal inconsistency in the
  source that should be verified against current product behavior before relying on it.
- The MVEL sample-expressions table references an `ec` helper object (`ec.getAttribute(...)`,
  `ec.integrationMapLookup(...)`) that is never defined or listed among the documented Studio Helper
  Objects (context/da/ftp/intsys/lp/message/mtable/parts/props/spring/util/vars/xmldiff) — likely a legacy
  alias or omission in the source; meaning unconfirmed.
- The `json-transformer` step's "Fail No Match" property is documented with two option labels, "true" and
  "fail" (p164), which looks like a typo for a true/false boolean — exact accepted values are unclear from
  the source.
- No page in this source addresses Connectors or EIB (Enterprise Interface Builder) in any depth beyond
  a one-line contrast on p15/p650 ("Workday provides 2 ways to perform integrations: Connectors ... EIB
  ...") — those remain unignested topics for this vault as of this writing.
- Given this vault also ingests a separate `Admin-Guide-Integrations` source (per raw/ directory listing),
  there may be overlapping or complementary coverage of integration systems, ISUs, and web services
  worth cross-referencing once both source pages exist — not reconciled here.

## Contradictions

None identified against other wiki pages at time of writing (no prior Studio-specific content existed in the
vault). See "Open questions" above for two internal inconsistencies found within this source itself
(PrismAnalytics operation options; json-transformer Fail No Match values).
