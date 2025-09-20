# API Documentation (Not fully tested, please test yourself first)

<html><head></head><body>

<p>The API is primarily webhook-driven. You submit a file for processing, and the server notifies your specified <code inline="">callback_url</code> when the job is complete.</p>
<p><strong>Base URL:</strong> <code inline="">https://your-server-address.com</code></p>

<h2>Authentication</h2>
<p>All API endpoints require authentication via a Bearer Token unless the server is running in <code inline="">LOCAL_ONLY_MODE</code>.</p>
<p>Include an OIDC access token in the <code inline="">Authorization</code> header of your requests.</p>
<p><strong>Header format:</strong></p>
<pre><code class="language-text">Authorization: Bearer &lt;YOUR_OIDC_ACCESS_TOKEN&gt;
</code></pre>
<hr>
<h2>API v1 Endpoints</h2>
<p>This section details the primary endpoints for programmatic interaction.</p>
<h3>Process a File</h3>
<p>This is the main endpoint for submitting a file for any supported task. It accepts a file and task parameters, queues the job, and immediately returns a job identifier.</p>
<ul>
<li>
<p><strong>Endpoint:</strong> <code inline="">POST /api/v1/process</code></p>
</li>
<li>
<p><strong>Description:</strong> Submits a file for asynchronous processing. The result is sent to a callback URL.</p>
</li>
<li>
<p><strong>Request type:</strong> <code inline="">multipart/form-data</code></p>
</li>
</ul>
<h4>Form fields</h4>

Name | Required | Type | Description
-- | -- | -- | --
file | Yes | File | The file to be processed.
task_type | Yes | String | The type of task to perform. See Task Types section below for valid options.
callback_url | Yes | String | The URL where the server will send a POST request with the job results upon completion. Must be on the server's allowed list.
model_size | Optional | String | For transcription tasks. Specifies the Whisper model size (e.g., tiny, base, small). Defaults to base.
model_name | Optional | String | For tts tasks. Specifies the TTS model/voice to use (e.g., piper/en_US-lessac-medium). See GET /api/v1/tts-voices.
output_format | Optional | String | For conversion tasks. Specifies the tool and target format (e.g., libreoffice_pdf, ghostscript_pdf_screen, sox_wav_48k_16b).


<hr>
<h2>Example Workflow (Transcription)</h2>
<ol>
<li>
<p><strong>Submit the Job:</strong> Your application sends a <code inline="">POST</code> request to <code inline="">/api/v1/process</code> with your audio file, <code inline="">task_type=transcription</code>, and your <code inline="">callback_url</code>.</p>
</li>
<li>
<p><strong>Receive Job ID:</strong> The server immediately responds with <code inline="">202 Accepted</code> and a JSON body: <code inline="">{"job_id": "...", "status": "pending"}</code>. Your application should store this <code inline="">job_id</code>.</p>
</li>
<li>
<p><strong>Wait for Webhook:</strong> The server processes the file in the background. Your application waits for an incoming <code inline="">POST</code> request at the callback URL it provided.</p>
</li>
<li>
<p><strong>Handle Webhook:</strong> Once the job is done, the server sends the webhook payload to your callback URL:</p>
<ul>
<li>
<p>If <code inline="">status</code> is <code inline="">completed</code>, your application can now use the <code inline="">download_url</code> to fetch the resulting text file.</p>
</li>
<li>
<p>If <code inline="">status</code> is <code inline="">failed</code>, your application can inspect the <code inline="">error_message</code> to diagnose the issue.</p>
</li>
</ul>
</li>
<li>
<p><strong>(Optional) Check Status:</strong> At any point after submission, your application can make a <code inline="">GET</code> request to <code inline="">/job/{job_id}</code> to poll for the job's status.</p>
</li>
</ol>
<hr>
<h2>Notes</h2>
<ul>
<li>
<p>Ensure the <code inline="">callback_url</code> you provide is on the server’s allowed list.</p>
</li>
<li>
<p>The exact available <code inline="">output_format</code> values for <code inline="">conversion</code> tasks are defined in the server's <code inline="">settings.yml</code>.</p>
</li>
<li>
<p>Webhook requests may include an <code inline="">Authorization: Bearer &lt;callback_bearer_token&gt;</code> header if configured.</p>
</li>
</ul></body></html>


<hr>

---

# Settings File Documentation (`settings.yml`)

This file configures all the operational parameters of the File Processor server. It's written in YAML, a human-readable data format. The server reads this file on startup to determine its capabilities, limits, and behavior.

## `app_settings`

This section controls global application settings like file limits and allowed types.

-   `max_file_size_mb`: The maximum size for any single uploaded file, in megabytes. In the example, it's set to **2000 MB** (2 GB).
-   `app_public_url`: The publicly accessible URL of the server. This is crucial for generating correct download links in webhook notifications. It's commented out by default but should be set to your server's public address (e.g., `https://files.example.com`).
-   `allowed_all_extensions`: A comprehensive list of all file extensions that are permitted for upload across all tools. This acts as a primary security and validation filter. If an extension is not in this list, the file will be rejected.

***

## `auth_settings`

This section configures the OpenID Connect (OIDC) authentication, which is used to secure the web UI and the API.

**Important**: You need to whitelist the redirects
`https://your-server-address.com/`
and
`https://your-server-address.com/auth`

in your OAuth Application for this app.

-   `oidc_client_id`: The Client ID for this application, as registered with your OIDC provider.
-   `oidc_client_secret`: The Client Secret for this application. Keep this value confidential.
-   `oidc_server_metadata_url`: The URL to your OIDC provider's discovery document. This URL typically ends in `.well-known/openid-configuration` and allows the server to automatically discover other required endpoints.
-   `oidc_userinfo_endpoint`: The direct URL to fetch user profile information.
-   `oidc_end_session_endpoint`: The URL to redirect users to when they log out, ensuring their session with the OIDC provider is also terminated.
-   `admin_users`: A list of email addresses for users who should have administrator privileges. Admins can view and modify the server's settings from the UI.

***

## `webhook_settings`

This section controls the behavior of the API and its webhook notifications.

-   `enabled`: A boolean (`True` or `False`) that toggles the entire programmatic API (`/api/v1/...`). If `False`, all API calls will be rejected.
-   `allow_chunked_api_uploads`: A boolean (`True` or `False`) to enable or disable the chunked upload endpoints for the API. This is an advanced feature and can be left `False` if not needed.
-   `allowed_callback_urls`: A list of URL prefixes that are allowed to be used as callback URLs in API requests. This is a security measure to prevent the server from sending notifications to arbitrary, potentially malicious, endpoints.
-   `callback_bearer_token`: An optional secret token that the server will include in the `Authorization: Bearer <TOKEN>` header of every webhook it sends. This allows your receiving service to verify that the webhook is genuinely from this server.

***

## `transcription_settings`

Configures the audio transcription feature, which uses the Whisper model.

-   `whisper`:
    -   `compute_type`: Specifies the precision for model computation (e.g., `int8`, `float16`). `int8` is generally faster and uses less memory at a small cost to accuracy.
    -   `allowed_models`: A list of Whisper model sizes that users are allowed to choose from. The available models in the example are `tiny`, `base`, `small`, `medium`, `large-v3`, and `distil-large-v2`.

***

## `ocr_settings`

Configures the Optical Character Recognition (OCR) feature for PDF files, which uses OCRmyPDF.

-   `ocrmypdf`:
    -   `deskew`: If `True`, the tool will attempt to straighten crooked pages before performing OCR.
    -   `clean`: If `True`, the tool will clean up noise and specks from the pages.
    -   `optimize`: Sets the optimization level (0-3). `1` provides a good balance of size reduction and quality.
    -   `force_ocr`: If `True`, OCR will be performed even if the PDF already contains text.

***

## `tts_settings`

Configures the Text-to-Speech engines.

-   `piper`: Settings for the Piper TTS engine.
    -   `model_dir`: The local directory where Piper voice models are stored.
    -   `use_cuda`: If `True`, a compatible NVIDIA GPU will be used for synthesis, which is much faster. Requires the correct drivers and libraries to be installed.
    -   `synthesis_config`: Advanced parameters to control the voice generation.
        -   `length_scale`: Controls the speed of the speech (>1 is slower, <1 is faster).
        -   `noise_scale` / `noise_w`: Control the variability and expressiveness of the voice.
-   `kokoro`: Settings for the Kokoro TTS engine.
    -   `model_dir`: The directory where Kokoro's model files are stored.
    -   `command_template`: The shell command used to run Kokoro TTS. It uses placeholders like `{input}` and `{output}` that the server will replace with the correct file paths.

***

## `conversion_tools`

This is the largest section and defines all the file conversion capabilities of the server. Each top-level key (e.g., `libreoffice`, `ffmpeg`) represents a command-line tool that the server can use.

Each tool has the following structure:

-   `name`: The user-friendly name displayed in the UI (e.g., "LibreOffice").
-   `command_template`: The actual shell command to execute. The server uses placeholders like `{input}`, `{output}`, `{output_ext}`, etc., which are replaced with the appropriate values for each job.
-   `timeout`: The maximum number of seconds a job is allowed to run before being terminated.
-   `formats`: A dictionary where each key is a short identifier for an output format (e.g., `pdf`, `mp4_hevc`) and the value is the user-friendly description (e.g., "PDF Document", "MP4 Video (H.265/AAC)"). These are the options presented to the user in the UI.