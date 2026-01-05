# INJI-OpenID4VP - Architecture and Workflow Guide

## Table of Contents

1. [Introduction](#introduction)
2. [Core Architecture](#core-architecture)
3. [Component Reference](#component-reference)
4. [Workflow Guide](#workflow-guide)
5. [Security Considerations](#security-considerations)
6. [Error Handling](#error-handling)
7. [Platform Support](#platform-support)

---

## Introduction

**INJI-OpenID4VP** is a comprehensive Kotlin Multiplatform library implementing the [OpenID for Verifiable Presentations (OpenID4VP)](https://openid.net/specs/openid-4-verifiable-presentations-1_0.html) specification. It enables mobile wallets and applications to securely share verifiable credentials with verifiers using the OpenID4VP protocol.

### What is OpenID4VP?

OpenID4VP is a specification that defines how holders (users with digital wallets) can present verifiable credentials to verifiers (relying parties) in a secure, standardized way. It builds upon OAuth 2.0 and enables privacy-preserving credential sharing.

### Supported Specification Versions

- **OpenID for Verifiable Presentations - Draft 21**
- **OpenID for Verifiable Presentations - Draft 23**

### Key Features

| Feature | Supported Values |
|---------|------------------|
| **Device Flow** | Cross-device flow, Same-device flow (`direct_post`, `direct_post.jwt`) |
| **Client ID Scheme** | `pre-registered`, `redirect_uri`, `did` |
| **Request Verification Algorithms** | `Ed25519` |
| **Authorization Request Delivery** | By value (signed/unsigned), By reference (`request_uri`) |
| **Presentation Definition Delivery** | By value, By reference (`presentation_definition_uri`) |
| **Response Encryption (Content)** | `A256GCM` |
| **Response Encryption (Key)** | `ECDH-ES` |
| **Credential Formats** | `ldp_vc`, `mso_mdoc`, `dc+sd-jwt`, `vc+sd-jwt` |
| **Response Mode** | `direct_post`, `direct_post.jwt` (encrypted & unsigned) |
| **Response Type** | `vp_token` |

---

## Core Architecture

### High-Level Design

The library follows a modular, handler-based architecture with clear separation of concerns:

```
┌──────────────────────────────────────────────────────────────┐
│                    OpenID4VP (Main Facade)                    │
│           Entry point for all wallet operations               │
└──────────────────────────────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        ▼                   ▼                   ▼
┌──────────────┐   ┌─────────────────┐  ┌────────────────┐
│ Authorization│   │ Authorization   │  │   Network      │
│   Request    │   │   Response      │  │   Manager      │
│   Handler    │   │   Handler       │  │                │
└──────────────┘   └─────────────────┘  └────────────────┘
        │                   │
        ▼                   ▼
┌──────────────┐   ┌─────────────────┐
│ Client ID    │   │  Response Mode  │
│ Scheme Based │   │     Handler     │
│  Handlers    │   │                 │
└──────────────┘   └─────────────────┘
        │                   │
   ┌────┴────┐         ┌────┴────┐
   ▼    ▼    ▼         ▼         ▼
 ┌───┐┌───┐┌───┐   ┌─────┐  ┌──────┐
 │DID││URI││Pre│   │Post │  │Post+ │
 │   ││   ││Reg│   │     │  │ JWT  │
 └───┘└───┘└───┘   └─────┘  └──────┘
```

### Architecture Layers

#### 1. Presentation Layer (Public API)

**Class**: `OpenID4VP`  
**Location**: `io.mosip.openID4VP.OpenID4VP`

The main facade providing a clean, simplified API:

```kotlin
class OpenID4VP @JvmOverloads constructor(
    private val traceabilityId: String,
    private var walletMetadata: WalletMetadata? = null
)
```

**Responsibilities**:
- Orchestrates the entire OpenID4VP flow
- Delegates to specialized handlers
- Manages session state and nonces
- Error propagation and logging

#### 2. Request Processing Layer

**Package**: `io.mosip.openID4VP.authorizationRequest`

Handles parsing, validation, and processing of authorization requests from verifiers.

**Key Components**:

- **AuthorizationRequest**: Data class representing parsed authorization request
- **ClientIdSchemeBasedAuthorizationRequestHandler**: Strategy pattern base for handling different client ID schemes
- **Handler Implementations**:
  - `DidSchemeAuthorizationRequestHandler` - DID-based verification
  - `PreRegisteredSchemeAuthorizationRequestHandler` - Pre-registered client validation
  - `RedirectUriSchemeAuthorizationRequestHandler` - Redirect URI validation

#### 3. Response Construction Layer

**Package**: `io.mosip.openID4VP.authorizationResponse`

Constructs and sends verifiable presentations to verifiers.

**Key Components**:

- **AuthorizationResponseHandler**: Orchestrates VP token creation and submission
- **UnsignedVPToken**: Interface for format-specific unsigned tokens
  - `UnsignedLdpVPToken` (JSON-LD)
  - `UnsignedMdocVPToken` (ISO mDOC)
  - `UnsignedSdJwtVPToken` (SD-JWT)
- **VPToken**: Interface for format-specific signed tokens
- **VPTokenSigningResult**: Interface for signature results from wallet

#### 4. Security Layer

**Packages**: 
- `io.mosip.openID4VP.jwt.jws` (Signing)
- `io.mosip.openID4VP.jwt.jwe` (Encryption)

Handles cryptographic operations:

- **JWS (JSON Web Signature)**: Request signature verification
- **JWE (JSON Web Encryption)**: Response encryption for `direct_post.jwt`
- Supported algorithms: `Ed25519`, `ES256`, `ECDH-ES`, `A256GCM`

#### 5. Network Layer

**Package**: `io.mosip.openID4VP.networkManager`

Abstraction for HTTP communications:

```kotlin
interface NetworkManagerClient {
    suspend fun sendHTTPRequest(
        url: String,
        method: HttpMethod,
        headers: Map<String, String>,
        body: String? = null
    ): NetworkResponse
}
```

---

## Component Reference

### 1. OpenID4VP (Main Facade)

**Constructor Parameters**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `traceabilityId` | String | Unique identifier for tracking requests/responses across the flow |
| `walletMetadata` | WalletMetadata? | Wallet capabilities (formats, algorithms, client ID schemes) |

**Core Methods**:

#### `authenticateVerifier()`

Validates incoming authorization request from verifier.

```kotlin
fun authenticateVerifier(
    urlEncodedAuthorizationRequest: String,
    trustedVerifiers: List<Verifier>,
    shouldValidateClient: Boolean = true
): AuthorizationRequest
```

**Workflow**:
1. Generate wallet nonce for session
2. Parse URL-encoded request or fetch via `request_uri`
3. Validate client ID against trusted verifiers
4. Verify request signature (if signed)
5. Parse presentation definition
6. Validate wallet capabilities against request requirements
7. Return validated `AuthorizationRequest` object

**Returns**: `AuthorizationRequest` containing:
- `clientId` - Verifier identifier
- `responseUri` - Where to send VP token
- `presentationDefinition` - Credentials requested
- `clientMetadata` - Verifier capabilities (encryption keys, formats)
- `nonce` - Anti-replay protection
- `state` - Session correlation

#### `constructUnsignedVPToken()`

Builds unsigned VP tokens for wallet to sign.

```kotlin
fun constructUnsignedVPToken(
    verifiableCredentials: Map<String, Map<FormatType, List<Any>>>,
    holderId: String? = null,
    signatureSuite: String? = null
): Map<FormatType, UnsignedVPToken>
```

**Parameters**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `verifiableCredentials` | Map<String, Map<FormatType, List<Any>>> | Yes | Credentials organized by input descriptor ID and format |
| `holderId` | String? | For LDP_VC | Holder's DID or identifier |
| `signatureSuite` | String? | For LDP_VC | Signature suite (e.g., `Ed25519Signature2018`) |

**Returns**: Map of unsigned tokens by format:

```kotlin
Map<FormatType, UnsignedVPToken> = mapOf(
    FormatType.LDP_VC to UnsignedLdpVPToken(
        dataToSign = "base64EncodedCanonicalizedData"
    ),
    FormatType.MSO_MDOC to UnsignedMdocVPToken(
        docTypeToDeviceAuthenticationBytes = mapOf(
            "org.iso.18013.5.1.mDL" to "base64Bytes"
        )
    ),
    FormatType.VC_SD_JWT to UnsignedSdJwtVPToken(
        uuidToUnsignedKBT = mapOf(
            "uuid-123" to "header.payload" // Unsigned KB-JWT
        )
    )
)
```

**Workflow**:
1. Validate credentials not empty
2. Match credentials to input descriptors
3. For each format:
   - **LDP_VC**: Canonicalize VP JSON, return data to sign
   - **MSO_MDOC**: Construct DeviceAuthentication structure
   - **SD-JWT**: Build Key Binding JWT (KB-JWT) header and payload
4. Create presentation submission mapping
5. Return unsigned tokens

#### `sendVPResponseToVerifier()`

Submits signed VP tokens to verifier.

```kotlin
fun sendVPResponseToVerifier(
    vpTokenSigningResults: Map<FormatType, VPTokenSigningResult>
): VerifierResponse
```

**Parameters**:

```kotlin
// LDP VC Signature Result
val ldpResult = LdpVPTokenSigningResult(
    jws = "eyJhbGc...signature",  // Complete JWS
    signatureAlgorithm = "Ed25519Signature2018",
    publicKey = "did:key:z6Mk...",
    domain = "example.com"
)

// mDOC Signature Result
val mdocResult = MdocVPTokenSigningResult(
    docTypeToDeviceAuthentication = mapOf(
        "org.iso.18013.5.1.mDL" to DeviceAuthentication(
            signature = "base64Signature",
            algorithm = "ES256"
        )
    )
)

// SD-JWT Signature Result
val sdJwtResult = SdJwtVPTokenSigningResult(
    uuidToKbJWTSignature = mapOf(
        "uuid-123" to "signaturePart"  // Just signature, not full JWT
    )
)

val results = mapOf(
    FormatType.LDP_VC to ldpResult,
    FormatType.MSO_MDOC to mdocResult,
    FormatType.VC_SD_JWT to sdJwtResult
)
```

**Returns**: `VerifierResponse`

```kotlin
data class VerifierResponse(
    val statusCode: Int,              // HTTP status code
    val redirectUri: String,          // Where wallet should redirect user
    val additionalParams: Map<String, Any>,  // Additional response data
    val headers: Map<String, Any>     // HTTP headers
)
```

**Workflow**:
1. Reconstruct complete VP tokens from signatures
2. Build `vp_token` (single token or array)
3. Create `presentation_submission` with descriptor mappings
4. Determine response mode (`direct_post` or `direct_post.jwt`)
5. If encrypted mode:
   - Fetch verifier's encryption key from `client_metadata.jwks`
   - Encrypt response as JWE
6. HTTP POST to `response_uri`
7. Return verifier's response

#### `sendErrorInfoToVerifier()`

Notifies verifier of errors.

```kotlin
fun sendErrorInfoToVerifier(
    exception: Exception
): VerifierResponse
```

Sends standardized OAuth 2.0 error response:

```json
{
  "error": "invalid_request",
  "error_description": "User denied credential sharing"
}
```

---

### 2. AuthorizationRequest

**Data Class**: Represents validated authorization request

```kotlin
data class AuthorizationRequest(
    val clientId: String,
    val responseType: String,              // Always "vp_token"
    val responseMode: String?,             // "direct_post" or "direct_post.jwt"
    var presentationDefinition: PresentationDefinition,
    val responseUri: String?,
    val redirectUri: String?,
    val nonce: String,
    val walletNonce: String?,
    val state: String?,
    var clientMetadata: ClientMetadata? = null,
    val clientIdScheme: String? = null     // "did", "redirect_uri", "pre-registered"
)
```

**Key Nested Objects**:

#### PresentationDefinition

```kotlin
data class PresentationDefinition(
    val id: String,
    val inputDescriptors: List<InputDescriptor>,
    val name: String? = null,
    val purpose: String? = null
)

data class InputDescriptor(
    val id: String,                        // Unique identifier
    val format: Map<String, Any>?,         // Supported formats
    val constraints: Constraints,
    val name: String? = null,
    val purpose: String? = null
)

data class Constraints(
    val fields: List<Fields>?,             // JSONPath selectors
    val limitDisclosure: String? = null    // "required" or "preferred"
)

data class Fields(
    val path: List<String>,                // JSONPath: ["$.type", "$.credentialSubject.degree"]
    val filter: Map<String, Any>? = null,
    val purpose: String? = null
)
```

**Example**:

```kotlin
PresentationDefinition(
    id = "university-degree-verification",
    inputDescriptors = listOf(
        InputDescriptor(
            id = "degree-credential",
            format = mapOf(
                "ldp_vc" to mapOf(
                    "proof_type" to listOf("Ed25519Signature2018")
                )
            ),
            constraints = Constraints(
                fields = listOf(
                    Fields(path = listOf("$.type")),
                    Fields(path = listOf("$.credentialSubject.degree.type"))
                )
            )
        )
    )
)
```

#### ClientMetadata

```kotlin
data class ClientMetadata(
    val clientName: String?,
    val logoUri: String?,
    val authorizationEncryptedResponseAlg: String?,  // "ECDH-ES"
    val authorizationEncryptedResponseEnc: String?,  // "A256GCM"
    val vpFormats: Map<String, Any>?,
    val jwks: Jwks?                                  // Encryption keys
)

data class Jwks(
    val keys: List<Jwk>
)

data class Jwk(
    val kty: String,    // "OKP", "EC", "RSA"
    val crv: String?,   // "X25519", "Ed25519", "P-256"
    val use: String?,   // "enc", "sig"
    val x: String?,     // Base64URL-encoded public key
    val alg: String?,   // "ECDH-ES", "ES256"
    val kid: String     // Key identifier
)
```

---

### 3. Client ID Scheme Handlers

OpenID4VP supports three client identification schemes, each with different trust and verification requirements:

#### 3.1 Pre-Registered Scheme

**Handler**: `PreRegisteredSchemeAuthorizationRequestHandler`

**Trust Model**: Wallet pre-configures trusted verifiers

**Validation**:
1. Check `clientId` exists in `trustedVerifiers` list
2. Verify `response_uri` matches allowed URIs
3. If signed request:
   - Fetch public key from `jwksUri`
   - Verify JWS signature
4. If unsigned request:
   - Check `allowUnsignedRequest` is true
   - Require `shouldValidateClient` not enforced

**Example**:

```kotlin
val trustedVerifiers = listOf(
    Verifier(
        clientId = "https://university.example.com",
        responseUri = listOf(
            "https://university.example.com/verify/callback"
        ),
        jwksUri = "https://university.example.com/.well-known/jwks.json",
        allowUnsignedRequest = false
    )
)
```

#### 3.2 Redirect URI Scheme

**Handler**: `RedirectUriSchemeAuthorizationRequestHandler`

**Trust Model**: `clientId` equals `redirect_uri` (self-issued)

**Validation**:
1. Verify `clientId` == `redirect_uri`
2. Only unsigned requests allowed (per spec)
3. No signature verification needed

**Use Case**: Ad-hoc verifiers, one-time interactions

**Specification Reference**: [Section 5.10.4](https://openid.net/specs/openid-4-verifiable-presentations-1_0-ID3.html#section-5.10.4-2.1)

#### 3.3 DID Scheme

**Handler**: `DidSchemeAuthorizationRequestHandler`

**Trust Model**: Decentralized identifiers with resolvable keys

**Validation**:
1. `clientId` must be a valid DID (e.g., `did:web:example.com`)
2. Request MUST be signed (unsigned not allowed)
3. Resolve DID to DID Document
4. Extract verification method with `publicKeyMultibase`
5. Verify JWS signature using resolved public key

**Example**:

```kotlin
// Authorization Request
clientId = "did:web:university.example.com"
clientIdScheme = "did"
request = "eyJhbG..." // Signed JWT

// DID Document (resolved)
{
  "@context": ["https://www.w3.org/ns/did/v1"],
  "id": "did:web:university.example.com",
  "verificationMethod": [{
    "id": "did:web:university.example.com#key-1",
    "type": "Ed25519VerificationKey2020",
    "controller": "did:web:university.example.com",
    "publicKeyMultibase": "z6MkpTHR8V..."
  }]
}
```

---

### 4. Response Mode Handlers

#### 4.1 Direct Post

**Handler**: `DirectPostResponseModeHandler`

**Characteristics**:
- Plain JSON POST to `response_uri`
- No encryption
- Suitable for backend-to-backend communication

**Request Body**:

```json
{
  "vp_token": "<signed_vp_token_or_array>",
  "presentation_submission": {
    "id": "submission-1",
    "definition_id": "university-degree",
    "descriptor_map": [
      {
        "id": "degree-credential",
        "format": "ldp_vc",
        "path": "$",
        "path_nested": {
          "format": "ldp_vc",
          "path": "$.verifiableCredential[0]"
        }
      }
    ]
  },
  "state": "af0ifjsldkj"
}
```

#### 4.2 Direct Post JWT

**Handler**: `DirectPostJwtResponseModeHandler`

**Characteristics**:
- Response encrypted as JWE
- Provides confidentiality in untrusted channels
- Requires verifier's encryption key in `client_metadata.jwks`

**Process**:
1. Serialize response to JSON
2. Fetch encryption key from `client_metadata.jwks` (use `enc`)
3. Encrypt using ECDH-ES + A256GCM
4. POST JWE string

**Request Body**:

```json
{
  "response": "eyJhbGciOiJFQ0RILUVTIiwiZW5jIjoiQTI1NkdDTSIsImtpZCI6ImVuYy1rZXktMSJ9...."
}
```

**JWE Structure**:
```
<header>.<encrypted_key>.<iv>.<ciphertext>.<tag>
```

---

### 5. WalletMetadata

Describes wallet capabilities to verifier.

```kotlin
data class WalletMetadata(
    val presentationDefinitionURISupported: Boolean = true,
    val vpFormatsSupported: Map<FormatType, VPFormatSupported>,
    val clientIdSchemesSupported: List<ClientIdScheme>? = listOf(ClientIdScheme.PRE_REGISTERED),
    val requestObjectSigningAlgValuesSupported: List<RequestSigningAlgorithm>? = null,
    val authorizationEncryptionAlgValuesSupported: List<KeyManagementAlgorithm>? = null,
    val authorizationEncryptionEncValuesSupported: List<ContentEncryptionAlgorithm>? = null
)

data class VPFormatSupported(
    val algValuesSupported: List<String>  // ["EdDSA", "ES256"]
)
```

**Example**:

```kotlin
val walletMetadata = WalletMetadata(
    presentationDefinitionURISupported = true,
    vpFormatsSupported = mapOf(
        FormatType.LDP_VC to VPFormatSupported(
            algValuesSupported = listOf("Ed25519Signature2018", "Ed25519Signature2020")
        ),
        FormatType.MSO_MDOC to VPFormatSupported(
            algValuesSupported = listOf("ES256")
        ),
        FormatType.VC_SD_JWT to VPFormatSupported(
            algValuesSupported = listOf("ES256", "EdDSA")
        )
    ),
    clientIdSchemesSupported = listOf(
        ClientIdScheme.PRE_REGISTERED,
        ClientIdScheme.REDIRECT_URI,
        ClientIdScheme.DID
    ),
    requestObjectSigningAlgValuesSupported = listOf(
        RequestSigningAlgorithm.EdDSA
    ),
    authorizationEncryptionAlgValuesSupported = listOf(
        KeyManagementAlgorithm.ECDH_ES
    ),
    authorizationEncryptionEncValuesSupported = listOf(
        ContentEncryptionAlgorithm.A256GCM
    )
)
```

---

## Workflow Guide

### Workflow 1: Cross-Device Flow (Pre-Registered Verifier)

**Scenario**: User scans QR code at a kiosk to prove university degree.

```
┌─────────┐          ┌─────────┐          ┌────────┐
│ Verifier│          │  Wallet │          │OpenID4VP│
└────┬────┘          └────┬────┘          └────┬───┘
     │                    │                    │
     │  1. Generate Auth  │                    │
     │     Request        │                    │
     │                    │                    │
     │  2. Display QR Code│                    │
     ├──────────────────► │                    │
     │  (url?request=...)  │                    │
     │                    │                    │
     │                    │  3. Scan QR & Parse│
     │                    ├───────────────────►│
     │                    │                    │
     │                    │  4. Validate Request│
     │                    │    - Verify client_id
     │                    │    - Check signature
     │                    │    - Parse pres_def
     │                    │◄───────────────────┤
     │                    │  AuthorizationRequest
     │                    │                    │
     │  5. User Selects   │                    │
     │     Credentials    │                    │
     │                    │                    │
     │                    │  6. Build Unsigned VP
     │                    ├───────────────────►│
     │                    │◄───────────────────┤
     │                    │  UnsignedVPToken   │
     │                    │                    │
     │  7. Sign VP Token  │                    │
     │     (wallet crypto)│                    │
     │                    │                    │
     │                    │  8. Submit VP Token│
     │                    ├───────────────────►│
     │  9. POST vp_token  │                    │
     │◄───────────────────┼────────────────────┤
     │  + pres_submission │                    │
     │                    │                    │
     │ 10. Verify & Respond│                   │
     ├───────────────────►│                    │
     │  redirect_uri      │                    │
```

**Code Example**:

```kotlin
// Step 1: Initialize library
val openID4VP = OpenID4VP(
    traceabilityId = UUID.randomUUID().toString(),
    walletMetadata = walletMetadata
)

// Step 2: User scans QR code
val qrData = "openid4vp://?client_id=https://verifier.com&response_type=vp_token&..."

// Step 3: Authenticate verifier
val trustedVerifiers = listOf(
    Verifier(
        clientId = "https://verifier.com",
        responseUri = listOf("https://verifier.com/callback"),
        jwksUri = "https://verifier.com/.well-known/jwks.json",
        allowUnsignedRequest = false
    )
)

try {
    val authRequest = openID4VP.authenticateVerifier(
        urlEncodedAuthorizationRequest = qrData,
        trustedVerifiers = trustedVerifiers,
        shouldValidateClient = true
    )
    
    // Step 4: Show user what credentials are requested
    val inputDescriptors = authRequest.presentationDefinition.inputDescriptors
    // Display to user: "University requests your Degree Credential"
    
    // Step 5: User selects credentials from wallet
    val selectedCredentials = mapOf(
        "degree-credential" to mapOf(
            FormatType.LDP_VC to listOf(userDegreeLdpVc)
        )
    )
    
    // Step 6: Build unsigned VP token
    val unsignedTokens = openID4VP.constructUnsignedVPToken(
        verifiableCredentials = selectedCredentials,
        holderId = "did:key:z6MkuserDID",
        signatureSuite = "Ed25519Signature2018"
    )
    
    // Step 7: Sign with wallet's private key
    val ldpUnsigned = unsignedTokens[FormatType.LDP_VC] as UnsignedLdpVPToken
    val signature = walletCrypto.sign(
        data = Base64.decode(ldpUnsigned.dataToSign),
        privateKey = walletPrivateKey
    )
    
    val ldpSigningResult = LdpVPTokenSigningResult(
        jws = buildJWS(ldpUnsigned.dataToSign, signature),
        signatureAlgorithm = "Ed25519Signature2018",
        publicKey = walletPublicKey,
        domain = authRequest.clientId
    )
    
    // Step 8: Send to verifier
    val response = openID4VP.sendVPResponseToVerifier(
        vpTokenSigningResults = mapOf(
            FormatType.LDP_VC to ldpSigningResult
        )
    )
    
    // Step 9: Handle verifier response
    if (response.statusCode == 200) {
        // Success! Redirect user
        navigateTo(response.redirectUri)
    }
    
} catch (e: OpenID4VPExceptions) {
    // Handle errors
    when (e) {
        is OpenID4VPExceptions.InvalidVerifier -> {
            showError("Untrusted verifier")
        }
        is OpenID4VPExceptions.AccessDenied -> {
            openID4VP.sendErrorInfoToVerifier(e)
        }
        else -> {
            showError(e.message)
        }
    }
}
```

---

### Workflow 2: Same-Device Flow with Request URI

**Scenario**: User clicks link in email to share health insurance card.

```
┌─────────┐       ┌─────────┐       ┌────────┐       ┌──────────┐
│ Verifier│       │  Wallet │       │OpenID4VP│      │Request URI│
└────┬────┘       └────┬────┘       └────┬───┘       └────┬─────┘
     │                 │                 │                 │
     │ 1. Send Email   │                 │                 │
     │    with Link    │                 │                 │
     ├────────────────►│                 │                 │
     │ openid4vp://?   │                 │                 │
     │ request_uri=... │                 │                 │
     │                 │                 │                 │
     │                 │ 2. Parse request_uri              │
     │                 ├────────────────►│                 │
     │                 │                 │                 │
     │                 │                 │ 3. GET request_uri
     │                 │                 ├────────────────►│
     │                 │                 │                 │
     │                 │                 │ 4. Return JWT   │
     │                 │                 │◄────────────────┤
     │                 │                 │                 │
     │                 │                 │ 5. Verify JWT   │
     │                 │                 │    signature    │
     │                 │◄────────────────┤                 │
     │                 │ AuthorizationRequest              │
     │                 │                 │                 │
     │  [Continue as Workflow 1]         │                 │
```

**Code Example**:

```kotlin
// URL from email
val link = "openid4vp://?client_id=https://insurance.com&request_uri=https://insurance.com/req/abc123&request_uri_method=get"

// Library automatically fetches and validates
val authRequest = openID4VP.authenticateVerifier(
    urlEncodedAuthorizationRequest = link,
    trustedVerifiers = trustedInsurers,
    shouldValidateClient = true
)

// If request_uri_method=post, wallet metadata is sent in POST body
// Library handles this automatically based on request_uri_method parameter
```

---

### Workflow 3: DID-Based Verifier (Encrypted Response)

**Scenario**: Decentralized verifier requesting driver's license via DID.

```kotlin
// Authorization Request with DID client_id_scheme
val qrData = """
openid4vp://?
  client_id=did:web:dmv.example.com&
  client_id_scheme=did&
  request=eyJhbGciOiJFZDI1NTE5IiwidHlwIjoiSldUIn0...
""".trimIndent()

// No need to pre-register - DID is self-verifying
val authRequest = openID4VP.authenticateVerifier(
    urlEncodedAuthorizationRequest = qrData,
    trustedVerifiers = emptyList(),  // DID scheme doesn't require pre-registration
    shouldValidateClient = false
)

// Check if response encryption required
if (authRequest.responseMode == "direct_post.jwt") {
    println("Response will be encrypted")
    println("Using key: ${authRequest.clientMetadata?.jwks?.keys?.first()?.kid}")
}

// Library automatically encrypts response when sending
```

---

### Workflow 4: SD-JWT Credentials with Selective Disclosure

**Scenario**: Share age verification from SD-JWT driver's license.

```kotlin
// SD-JWT credential with selective disclosures
val sdJwtCredential = """
eyJhbGciOiJFUzI1NiIsInR5cCI6InZjK3NkLWp3dCJ9.eyJpc3MiOiJodHRwczovL2RtdiIsInN1YiI6ImRpZDpleGFtcGxlOmhvbGRlciIsIl9zZCI6WyJhYmMxMjMiLCJkZWY0NTYiXSwiY25mIjp7ImtpZCI6ImRpZDpqd2s6ZXlKcmRIa2lPaUpGUXlKOS4uLiJ9fQ.signature~WyJzYWx0IiwiZ2l2ZW5fbmFtZSIsIkpvaG4iXQ~WyJzYWx0IiwiYWdlX292ZXJfMjEiLHRydWVd~
""".trimIndent()

// Presentation definition requests only age_over_21
val selectedCredentials = mapOf(
    "age-verification" to mapOf(
        FormatType.VC_SD_JWT to listOf(sdJwtCredential)
    )
)

val unsignedTokens = openID4VP.constructUnsignedVPToken(
    verifiableCredentials = selectedCredentials
)

// For SD-JWT, library creates KB-JWT (Key Binding JWT)
val sdJwtUnsigned = unsignedTokens[FormatType.VC_SD_JWT] as UnsignedSdJwtVPToken

// Sign KB-JWT
sdJwtUnsigned.uuidToUnsignedKBT.forEach { (uuid, unsignedKBT) ->
    val (header, payload) = unsignedKBT.split(".")
    val signature = signWithKeyFromCnf(header, payload)
    
    kbJwtSignatures[uuid] = signature
}

val sdJwtSigningResult = SdJwtVPTokenSigningResult(
    uuidToKbJWTSignature = kbJwtSignatures
)

// Send to verifier
openID4VP.sendVPResponseToVerifier(
    vpTokenSigningResults = mapOf(
        FormatType.VC_SD_JWT to sdJwtSigningResult
    )
)

// Final vp_token will be: <issuer-signed-jwt>~<disclosure1>~<disclosure2>~<kb-jwt>
```

---

### Workflow 5: Multiple Credential Formats

**Scenario**: Share both mDL (mso_mdoc) and university degree (ldp_vc).

```kotlin
val selectedCredentials = mapOf(
    "mobile-drivers-license" to mapOf(
        FormatType.MSO_MDOC to listOf(mdlCredential)
    ),
    "university-degree" to mapOf(
        FormatType.LDP_VC to listOf(degreeCredential)
    )
)

val unsignedTokens = openID4VP.constructUnsignedVPToken(
    verifiableCredentials = selectedCredentials,
    holderId = "did:key:holder123",  // For LDP_VC
    signatureSuite = "Ed25519Signature2018"
)

// Sign mDOC DeviceAuthentication
val mdocUnsigned = unsignedTokens[FormatType.MSO_MDOC] as UnsignedMdocVPToken
val mdocSignatures = mdocUnsigned.docTypeToDeviceAuthenticationBytes.mapValues { (docType, bytes) ->
    DeviceAuthentication(
        signature = signMdocDeviceAuth(Base64.decode(bytes)),
        algorithm = "ES256"
    )
}

// Sign LDP VP
val ldpUnsigned = unsignedTokens[FormatType.LDP_VC] as UnsignedLdpVPToken
val ldpJws = signLdpVP(ldpUnsigned.dataToSign)

// Submit both
val response = openID4VP.sendVPResponseToVerifier(
    vpTokenSigningResults = mapOf(
        FormatType.MSO_MDOC to MdocVPTokenSigningResult(
            docTypeToDeviceAuthentication = mdocSignatures
        ),
        FormatType.LDP_VC to LdpVPTokenSigningResult(
            jws = ldpJws,
            signatureAlgorithm = "Ed25519Signature2018",
            publicKey = walletPublicKey,
            domain = authRequest.clientId
        )
    )
)

// vp_token will be an array: [<ldp_vp>, <mdoc_vp>]
```

---

## Security Considerations

### 1. Request Authenticity

**Signed Requests**:
- Required for: `did` and `pre-registered` (when `allowUnsignedRequest=false`)
- Algorithm: `Ed25519` (EdDSA)
- Verification:
  - Extract kid from JWT header
  - Resolve public key (DID Document or JWKS)
  - Verify signature using Nimbus JOSE+JWT

**Unsigned Requests**:
- Allowed for: `redirect_uri` (always), `pre-registered` (if configured)
- Risk: No cryptographic binding to verifier identity
- Mitigation: Wallet validates `response_uri` matches expected domain

### 2. Response Confidentiality

**Direct Post JWT** (`response_mode=direct_post.jwt`):
- **Encryption Algorithm**: ECDH-ES (Elliptic Curve Diffie-Hellman Ephemeral Static)
- **Content Encryption**: A256GCM (AES-256 Galois/Counter Mode)
- **Key Source**: `client_metadata.jwks` (verifier's public encryption key)

**Process**:
1. Generate ephemeral ECDH key pair
2. Perform ECDH agreement with verifier's static public key
3. Derive Content Encryption Key (CEK)
4. Encrypt response JSON with AES-256-GCM
5. Construct JWE compact serialization

### 3. Replay Protection

**Nonce Management**:
- **Verifier Nonce**: Included in authorization request, echoed in VP token
- **Wallet Nonce**: Generated per session, included in wallet response
- **Purpose**: Prevents replaying old VP tokens

**State Parameter**:
- Correlates authorization request with response
- CSRF protection for OAuth 2.0 flows

### 4. Holder Binding

**Purpose**: Prove the VP presenter is the credential subject

**LDP_VC**: 
- Domain binding in proof
- Signature includes `@context`, `challenge`, `domain`

**MSO_MDOC**:
- DeviceAuthentication signed by holder's device key
- Includes `sessionTranscript` with verifier nonce

**SD-JWT**:
- Key Binding JWT (KB-JWT) signed by key in `cnf` claim
- Payload includes `nonce`, `aud` (verifier), `iat`

### 5. Trust Establishment

**Pre-Registered**:
- Wallet maintains allowlist of `(clientId, responseUri, jwksUri)`
- Out-of-band trust establishment

**DID**:
- Trust in DID infrastructure (resolver, registry)
- Cryptographic verification of DID controller

**Redirect URI**:
- Weakest: No prior trust required
- Suitable only for low-risk scenarios

---

## Error Handling

### Exception Hierarchy

```kotlin
sealed class OpenID4VPExceptions(
    val errorCode: String,
    override val message: String,
    val className: String,
    var verifierResponse: VerifierResponse? = null
)
```

### Standard Error Codes (OAuth 2.0 Compatible)

| Exception Class | Error Code | Description |
|----------------|------------|-------------|
| `InvalidVerifier` | `invalid_client` | Client ID not in trusted list |
| `AccessDenied` | `access_denied` | User denied credential sharing |
| `InvalidQueryParams` | `invalid_request` | Malformed authorization request |
| `InvalidData` | `invalid_request` | Invalid or missing data |
| `MissingInput` | `invalid_request` | Required parameter missing |
| `JWTVerificationFailed` | `invalid_request` | Signature verification failed |
| `NetworkRequestFailed` | `server_error` | HTTP request failed |
| `DecodingException` | `invalid_request` | URL decoding failed |

### Error Response to Verifier

When an exception occurs, the library can notify the verifier:

```kotlin
try {
    // ... OpenID4VP operations
} catch (e: OpenID4VPExceptions) {
    // Automatically sends error to verifier
    val verifierResponse = openID4VP.sendErrorInfoToVerifier(e)
    
    // Verifier receives:
    // {
    //   "error": "invalid_client",
    //   "error_description": "Client ID not in trusted verifiers list",
    //   "state": "original-state-value"
    // }
    
    // Check if verifier acknowledged
    if (verifierResponse.statusCode == 200) {
        println("Verifier acknowledged error")
    }
}
```

### User-Initiated Denial

```kotlin
// User clicks "Deny" button
val denial = OpenID4VPExceptions.AccessDenied(
    message = "User declined to share credentials",
    className = "WalletActivity"
)

val response = openID4VP.sendErrorInfoToVerifier(denial)

// Navigate user back to verifier
navigateTo(response.redirectUri)
```

---

## Platform Support

### Kotlin Multiplatform

The library targets multiple platforms:

- **Android**: AAR artifact (`inji-openid4vp-aar`)
- **JVM**: JAR artifact (`inji-openid4vp-jar`)
- **iOS**: Swift binding available ([inji-openid4vp-ios-swift](https://github.com/mosip/inji-openid4vp-ios-swift))

### Source Set Structure

```
src/
├── commonMain/        # Shared logic (protocol, validation)
├── commonTest/        # Shared tests
├── androidMain/       # Android-specific (Base64, networking)
├── androidUnitTest/   # Android tests
├── jvmMain/           # JVM-specific (cryptography)
└── jvmTest/           # JVM tests
```

### Dependencies

**Core**:
- `kotlinx.serialization` - JSON parsing
- `kotlinx.coroutines` - Asynchronous operations

**JVM/Android**:
- `com.nimbusds:nimbus-jose-jwt` - JWT/JWE operations
- `okhttp3` - HTTP client (Android)
- `java.net.http.HttpClient` - HTTP client (JVM)

### Installation

**Gradle (Android)**:

```gradle
dependencies {
    implementation "io.mosip:inji-openid4vp-aar:0.6.0"
}
```

**Gradle (JVM)**:

```gradle
dependencies {
    implementation "io.mosip:inji-openid4vp-jar:0.6.0"
}
```

---

## Appendix: Credential Format Details

### LDP_VC (Linked Data Proof Verifiable Credential)

**Structure**:

```json
{
  "@context": [
    "https://www.w3.org/2018/credentials/v1"
  ],
  "type": ["VerifiablePresentation"],
  "verifiableCredential": [
    {
      "@context": ["https://www.w3.org/2018/credentials/v1"],
      "type": ["VerifiableCredential", "UniversityDegreeCredential"],
      "credentialSubject": { "degree": "Bachelor of Science" },
      "proof": { "type": "Ed25519Signature2018", "jws": "..." }
    }
  ],
  "proof": {
    "type": "Ed25519Signature2018",
    "created": "2024-01-01T00:00:00Z",
    "challenge": "nonce-from-verifier",
    "domain": "https://verifier.com",
    "jws": "eyJhbGc..."
  }
}
```

**Signing Process**:
1. Remove existing `proof` field
2. Canonicalize JSON using RDF Dataset Normalization
3. Hash canonicalized document (SHA-256)
4. Sign hash with holder's private key
5. Add `proof` object with JWS

### MSO_MDOC (Mobile Security Object - ISO 18013-5)

**Structure**: CBOR-encoded binary

**Key Components**:
- **IssuerAuth**: Issuer's signature (COSE_Sign1)
- **DeviceAuth**: Holder's signature proving possession
- **NameSpaces**: Data elements organized by namespace

**DeviceAuthentication Signing**:

```kotlin
// Input: DeviceAuthenticationBytes (CBOR)
deviceAuthenticationBytes = CBOR.encode([
  "DeviceAuthentication",
  sessionTranscript,  // Includes verifier nonce
  docType,
  deviceNameSpacesBytes
])

// Sign with device key
signature = sign(deviceAuthenticationBytes, devicePrivateKey)
```

### SD-JWT (Selective Disclosure JWT)

**Structure**:

```
<issuer-jwt>~<disclosure-1>~<disclosure-2>~...~<kb-jwt>
```

**Components**:

1. **Issuer-Signed JWT**: Contains selectively disclosable claims as `_sd` hashes
2. **Disclosures**: Base64URL-encoded `[salt, claim_name, claim_value]`
3. **Key Binding JWT**: Proves holder controls key in `cnf` claim

**KB-JWT Structure**:

```json
{
  "alg": "ES256",
  "typ": "kb+jwt"
}
.
{
  "nonce": "verifier-nonce",
  "aud": "https://verifier.com",
  "iat": 1699900000,
  "sd_hash": "sha256-hash-of-selected-disclosures"
}
.
<signature>
```

**sd_hash Calculation**:

```kotlin
val concatenated = disclosure1 + "~" + disclosure2 + "~" + ...
val hash = SHA256(concatenated)
val sdHash = Base64URL.encode(hash)
```

---

## Conclusion

The INJI-OpenID4VP library provides a comprehensive, production-ready implementation of the OpenID4VP specification. Its modular architecture supports multiple credential formats, client identification schemes, and response modes, making it suitable for a wide range of verifiable presentation use cases.

**Key Strengths**:
- Multi-format support (LDP_VC, mDOC, SD-JWT)
- Flexible trust models (pre-registered, DID, redirect URI)
- Strong security (encrypted responses, holder binding, replay protection)
- Kotlin Multiplatform (Android, JVM, iOS)
- Comprehensive error handling

**Recommended For**:
- Digital identity wallets
- Mobile driver's license apps
- Educational credential sharing
- Healthcare data exchange
- Decentralized identity solutions

For the latest updates and detailed API reference, visit the [official repository](https://github.com/mosip/inji-openid4vp).
