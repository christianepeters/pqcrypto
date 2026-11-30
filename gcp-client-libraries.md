# Testing Google Cloud CLI and Client Libraries for PQC

I tested this guide on 30 Nov 2026 and compiled it with the help of Gemini 4.

Google Cloud supports quantum-safe TLS 1.3 key exchange across the Google Cloud CLI (`gcloud`) and its client libraries, allowing clients to negotiate the hybrid post-quantum key exchange mechanism `X25519MLKEM768` when connecting to Google Cloud APIs (`*.googleapis.com`), which already support `X25519MLKEM768` on the server side (see [Testing Google APIs for PQC](https://github.com/christianepeters/pqcrypto/blob/main/googleapis.md)) to mitigate Store Now, Decrypt Later (SNDL) threats. This guide focuses on the CLI and the client library languages whose PQC transport prerequisites can be validated directly against published Google and upstream references (Python, Java, Rust, PHP, Ruby, C++, and Swift), with an end-to-end walkthrough in Python.

---

## 1. Prerequisites

### 1.1 Google Cloud CLI (`gcloud`)

Current `gcloud` releases (`v590.0.1+`, see the [SDK release notes](https://docs.cloud.google.com/sdk/docs/release-notes#59001_2026-10-22)) bundle a Python 3.14 runtime with `OpenSSL 3.5+` and `grpcio 1.84+`. Verify that `gcloud` uses its bundled TLS runtime:

```bash
gcloud version | head -n 6
GCLOUD_PY=$(gcloud info --quiet --format="value(basic.python_location)")
"$GCLOUD_PY" -c "import ssl, grpc; print('gcloud Python TLS:', ssl.OPENSSL_VERSION, '| grpcio:', grpc.__version__)"
```

Expected output:

```text
Google Cloud SDK 592.0.0
...
gcloud Python TLS: OpenSSL 3.5.9 29 Sep 2026 | grpcio: 1.84.1
```

### 1.2 Host OpenSSL 3.5+ Check

Transports that bundle BoringSSL or AWS-LC (such as Python `grpcio`) work out of the box, whereas REST transports and the local `openssl s_server` test below depend on host `OpenSSL >= 3.5.0`. Check the host version first:

```bash
openssl version
python3 -c "import ssl; print(ssl.OPENSSL_VERSION)"
```

Ubuntu 26.04 LTS (and 25.10) ships `OpenSSL 3.5+` natively. On older distributions such as Ubuntu 24.04 LTS or Cloud Shell (which still ships `OpenSSL 3.0.13`), build `OpenSSL 3.5+` into `${HOME}/openssl35` using [e.g., this guide](https://github.com/christianepeters/howto/blob/master/openssl.md), then link its certificate directory to `/etc/ssl` and persist `PATH` and `LD_LIBRARY_PATH` so both `openssl` and `python3` load it across shells:

```bash
if [ -d "${HOME}/openssl35/ssl" ] && [ ! -L "${HOME}/openssl35/ssl" ]; then
  mv "${HOME}/openssl35/ssl" "${HOME}/openssl35/ssl.orig"
fi
ln -snf /etc/ssl "${HOME}/openssl35/ssl"
echo 'export PATH="${HOME}/openssl35/bin:${PATH}"' >> ~/.bashrc
echo 'export LD_LIBRARY_PATH="${HOME}/openssl35/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"' >> ~/.bashrc
source ~/.bashrc
```

### 1.3 Minimum Dependencies Across Client Library Languages

| Language | gRPC Transport | HTTP / REST Transport | Runtime Check (Linux) | Public References |
| :--- | :--- | :--- | :--- | :--- |
| Python | `grpcio >= 1.83.0` (bundles BoringSSL) | Python `ssl` with `OpenSSL >= 3.5.0` | `python3 -c "import ssl, grpc; print(ssl.OPENSSL_VERSION, grpc.__version__)"` | [gRPC gRFC A120](https://github.com/grpc/proposal/blob/master/A120-postquantum-cryptography.md), [OpenSSL 3.5 Notes](https://openssl-library.org/news/openssl-3.5-notes/) |
| Java | `libraries-bom >= 26.88.0` (bundles BoringSSL) | `libraries-bom >= 26.88.0` (Conscrypt / BoringSSL); or `google-http-client >= 2.2.0` (`SslSocketConfigurator`, native default in JDK 27+) | `java -version && mvn -version` | [`google-cloud-java` PQC Guide](https://github.com/googleapis/google-cloud-java/blob/main/docs/post_quantum_cryptography_guide.md), [HTTP Client (`javanet`)](https://docs.cloud.google.com/java/docs/reference/google-http-client/latest/com.google.api.client.http.javanet), [v2.2.0 changelog](https://docs.cloud.google.com/java/docs/reference/google-http-client/latest/history) |
| Rust | Crates released `>= 2026-01-28` (`rustls` + `aws-lc-rs`) | Crates released `>= 2026-01-28` (`rustls` + `aws-lc-rs`) | `rustc --version` | [Rust PQC Guide](https://docs.cloud.google.com/rust/docs/post-quantum-cryptography) |
| PHP | `grpc >= 1.83.0` PECL extension (bundles BoringSSL) | PHP `ext-curl` with `OpenSSL >= 3.5.0` | `php -r "echo phpversion('grpc').' / '.curl_version()['ssl_version'].PHP_EOL;"` | [PHP PQC Guide](https://docs.cloud.google.com/php/docs/reference/help/getting-started#post-quantum-cryptography-pqc-support) |
| Ruby | `grpc >= 1.83.0` (bundles BoringSSL; `gapic-common >= 1.4.0`) | Ruby `openssl` with host `OpenSSL >= 3.5.0` | `ruby -ropenssl -e "puts OpenSSL::OPENSSL_LIBRARY_VERSION"` | [Ruby PQC Guide](https://docs.cloud.google.com/ruby/docs/reference/gapic-common/latest#post-quantum-key-exchange), [v1.6.0](https://docs.cloud.google.com/ruby/docs/reference/gapic-common/latest/CHANGELOG#160-2026-10-22), [v1.4.0](https://docs.cloud.google.com/ruby/docs/reference/gapic-common/latest/CHANGELOG#140-2026-09-23) |
| C++ | `gRPC >= 1.83.0` with BoringSSL or `OpenSSL >= 3.5.0` | `libcurl >= 7.73.0` with BoringSSL or `OpenSSL >= 3.5.0` | `g++ --version && openssl version` | [C++ PQC Guide](https://docs.cloud.google.com/cpp/docs/reference/help/post-quantum-cryptography) |
| Swift | `grpc-swift-2` via `swift-nio-ssl` (bundles `CNIOBoringSSL`) | `async-http-client` via `swift-nio-ssl` (bundles `CNIOBoringSSL`) | `swift --version` | [Swift PQC Guide](https://docs.cloud.google.com/swift/post-quantum-cryptography) |

For other Google Cloud client library languages such as Go, Node.js, and .NET, check the respective Google Cloud client library documentation ([Go](https://docs.cloud.google.com/go/docs/reference), [Node.js](https://docs.cloud.google.com/nodejs/docs/reference), [.NET](https://docs.cloud.google.com/dotnet/docs/reference)) together with the language runtime's TLS documentation for current `X25519MLKEM768` prerequisites and validation details.

---

## 2. Demo: Python Cloud SDK with Google Cloud APIs

### 2.1 Install the Python SDK Libraries

Create a virtual environment and install `grpcio >= 1.83.0` together with `google-cloud-kms` (gRPC) and `google-cloud-storage` (REST):

```bash
sudo apt update && sudo apt install -y python3-venv
python3 -m venv ~/pqc-sdk-venv
source ~/pqc-sdk-venv/bin/activate

pip install --no-cache-dir --upgrade pip
pip install --no-cache-dir --upgrade \
  "grpcio>=1.83.0" \
  google-cloud-kms \
  google-cloud-storage

python3 -c "import ssl, grpc; print('Python SSL:', ssl.OPENSSL_VERSION, '| grpcio:', grpc.__version__)"
```

### 2.2 Verify Client Negotiation Locally (`openssl s_server`)

Verify locally that the Python SDK negotiates `X25519MLKEM768` against an `OpenSSL 3.5+` server restricted to `X25519MLKEM768` (any client that does not offer it fails the handshake).

In **Terminal 1**, generate a temporary localhost certificate and start `openssl s_server`:

```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -keyout /tmp/pqc_key.pem -out /tmp/pqc_cert.pem -days 1 -nodes \
  -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost"

openssl s_server -accept 8443 \
  -cert /tmp/pqc_cert.pem -key /tmp/pqc_key.pem \
  -tls1_3 -groups X25519MLKEM768 -www
```

In **Terminal 2**, connect using the `KeyManagementServiceClient` REST transport without GCP credentials:

```bash
source ~/pqc-sdk-venv/bin/activate

python3 -c 'from google.cloud import kms_v1; from google.auth.credentials import AnonymousCredentials; s = kms_v1.KeyManagementServiceClient(credentials=AnonymousCredentials(), transport="rest")._transport._session; s.verify = "/tmp/pqc_cert.pem"; print(s.get("https://localhost:8443/").text)' | grep -E "Supported groups|Shared groups|Cipher is"
```

Expected output:

```text
Supported groups: X25519MLKEM768:x25519:secp256r1:x448:secp384r1:secp521r1:ffdhe2048:ffdhe3072
Shared groups: X25519MLKEM768
New, TLSv1.3, Cipher is TLS_AES_256_GCM_SHA384
```

Stop `openssl s_server` (`Ctrl+C` in Terminal 1) before proceeding to Section 2.3.

### 2.3 Run Live Calls Against Google Cloud APIs (`tshark`)

Because TLS 1.3 `ClientHello` (`type 1`) and `ServerHello` (`type 2`) messages transmit key share metadata in cleartext, `tshark` can verify on the wire that live SDK and `gcloud` API calls negotiate `X25519MLKEM768`.

In **Terminal 1**, start `tshark` on TCP port `443` (mapping `Unknown (4588)` on older Wireshark versions):

```bash
sudo DEBIAN_FRONTEND=noninteractive apt update && sudo DEBIAN_FRONTEND=noninteractive apt install -y tshark

sudo tshark -l -i any -o tcp.check_checksum:FALSE -f "tcp port 443" \
  -Y "tls.handshake.type == 1 or tls.handshake.type == 2" -O tls | \
  grep --line-buffered -E "Handshake Protocol: (Client|Server) Hello|Server Name:|Key Share Entry:" | \
  sed -u 's/Unknown (4588)/X25519MLKEM768 (0x11ec)/g'
```

In **Terminal 2**, execute live API calls across **gRPC** (`cloudkms.googleapis.com`), **REST** (`storage.googleapis.com`), and the **`gcloud` CLI**:

```bash
source ~/pqc-sdk-venv/bin/activate
PROJECT_ID=$(gcloud config get-value project)

# 1. Python SDK over gRPC (Cloud KMS via bundled BoringSSL in grpcio)
python3 -c "from google.cloud import kms_v1; print('KMS locations (gRPC):', len(kms_v1.KeyManagementServiceClient().list_locations(request={'name': 'projects/$PROJECT_ID'}, timeout=5).locations))"

# 2. Python SDK over REST (Cloud Storage via Python ssl + OpenSSL 3.5+)
python3 -c "from google.cloud import storage; print('GCS buckets (REST):  ', len(list(storage.Client(project='$PROJECT_ID').list_buckets(max_results=1, timeout=5))))"

# 3. Google Cloud CLI (gcloud via bundled OpenSSL 3.5+)
gcloud kms locations list --project="$PROJECT_ID" --limit=1
```

Expected output in **Terminal 1** (background handshakes such as `oauth2.googleapis.com` or `play.googleapis.com`, plus packet counters, may also appear; `TLSv1` / `TLSv1.2 Record Layer` labels are normal for TLS 1.3):

```text
Capturing on 'any'
    TLSv1 Record Layer: Handshake Protocol: Client Hello
        Handshake Protocol: Client Hello
                    Server Name: cloudkms.googleapis.com
                    Key Share Entry: Group: X25519MLKEM768 (0x11ec), Key Exchange length: 1216
                    Key Share Entry: Group: x25519, Key Exchange length: 32
    TLSv1.2 Record Layer: Handshake Protocol: Server Hello
        Handshake Protocol: Server Hello
                    Key Share Entry: Group: X25519MLKEM768 (0x11ec), Key Exchange length: 1120
    TLSv1 Record Layer: Handshake Protocol: Client Hello
        Handshake Protocol: Client Hello
                    Server Name: storage.googleapis.com
                    Key Share Entry: Group: X25519MLKEM768 (0x11ec), Key Exchange length: 1216
                    Key Share Entry: Group: x25519, Key Exchange length: 32
    TLSv1.2 Record Layer: Handshake Protocol: Server Hello
        Handshake Protocol: Server Hello
                    Key Share Entry: Group: X25519MLKEM768 (0x11ec), Key Exchange length: 1120
    TLSv1 Record Layer: Handshake Protocol: Client Hello
        Handshake Protocol: Client Hello
                    Server Name: cloudkms.googleapis.com
                    Key Share Entry: Group: X25519MLKEM768 (0x11ec), Key Exchange length: 1216
                    Key Share Entry: Group: x25519, Key Exchange length: 32
    TLSv1.2 Record Layer: Handshake Protocol: Server Hello
        Handshake Protocol: Server Hello
                    Key Share Entry: Group: X25519MLKEM768 (0x11ec), Key Exchange length: 1120
```
