# Installation

## Prerequisites

### Set up the Database

**Note:** Skip this section if you use the [Docker Deployment](#docker-deployment), as Docker Compose creates the database, its user and its tables automatically.

1. **Create database with {db_name}**

    ```
    CREATE DATABASE {db_name};
    ```

2. **Create a database user**

    ```
    CREATE USER '{db_user}'@'localhost' IDENTIFIED BY '{db_password}';
    GRANT ALL PRIVILEGES ON {db_name}.* TO '{db_user}'@'localhost';
    ```

3. **Create required database tables**

    ```
    use {db_name};

    create table if not exists sd (
	   request_id varchar(255) not null,
	   request_object text not null,
	   created_at timestamp not null default (UTC_TIMESTAMP()),
	   primary key (request_id),
	   INDEX idx_created_at (created_at)
    ) ENGINE=InnoDB default CHARSET=utf8mb4;
   
    create table if not exists sdo (
	   id int not null AUTO_INCREMENT,
	   request_id varchar(255) not null,
	   signed_data_object mediumtext,
	   error varchar(255),
	   created_at timestamp not null default (UTC_TIMESTAMP()),
	   primary key (id),
	   INDEX idx_request_id (request_id)
    ) ENGINE=InnoDB default CHARSET=utf8mb4; 
   ```

4. **Alternative: Create the tables with a script**

    Instead of step 3, you can create the tables with the script available in the `tools` folder. After creating the database and the user (steps 1 and 2), run:
    ```shell
    sudo mysql {db_name} < tools/db_create.sql
    ```

5. **Save the configuration parameters**

    Store the values used above (e.g., database name, user, and password). You will need them for the `.env` file in [Step 6: Configure the Application](#step-6-configure-the-application).

### Register Relying Party and Retrieve Key Pair and Certificate

To ensure the correct functionality of the **rQES Wallet-Driven Relying Party**, you must register the Relying Party in 
the [Testing Relying Party Registration](https://registry.serviceproviders.eudiw.dev/).

**Important:** Make sure that the DNS Name defined during registration matches the domain of your Relying Party exactly.

Use the following commands to extract the certificate and private key from a .p12 file returned by the *Testing Relying Party Registration*:
```shell
# Extract certificate in PEM format
openssl pkcs12 -in {p12 file} -nodes -nokeys -clcerts -out RP_CERT.crt

# Extract CA certificate in PEM format
openssl pkcs12 -in {p12 file} -nodes -nokeys -cacerts -out CA_CERT.crt

# Convert PEM certificate to DER format (optional)
openssl x509 -in RP_CERT.crt -out RP_CERT.cer -outform DER

# Extract private key
openssl pkcs12 -in {p12 file} -nodes -nocerts -out sk.key
```

If the .p12 file doesn't include the CA certificate, `CA_CERT.crt` will contain no certificate and you must obtain the CA certificate separately.

Alternatively, the application can use the .p12 file directly, without extracting its contents.

Place the files in a `certificates` folder in the project root. Their paths are set in the `.env` file, as described in [Step 6: Configure the Application](#step-6-configure-the-application).

## Local Deployment

### 1. Python

The EUDI Wallet-Driven Relying Party application was tested with

- Python version 3.10.12

and should only be used with Python 3.10 or higher.

If you don't have it installed, please downlod it from <https://www.python.org/downloads/> and follow the [Python Developer's Guide](https://devguide.python.org/getting-started/).

### 2. Flask

The EUDI Wallet-Driven Relying Party application was tested with

- Flask v. 2.3

and should only be used with Flask v. 2.3 or higher.

To install [Flask](https://flask.palletsprojects.com/en/2.3.x/), please follow the [Installation Guide](https://flask.palletsprojects.com/en/2.3.x/installation/).

### 3. Running the EUDI Wallet-Driven Relying Party Application

To run the application, follow these simple steps (some of which may have already been completed when installing Flask) for Linux/macOS or Windows.

#### Step 1: Clone the Repository

Clone the eudi-srv-web-walletdriven-signer-relyingparty-py repository from GitHub:

```shell
git clone git@github.com:eu-digital-identity-wallet/eudi-srv-web-walletdriven-signer-relyingparty-py.git
```

#### Step 2: Create a Virtual Environment

Create a `.venv` folder within the cloned repository:

```shell
cd eudi-srv-web-walletdriven-signer-relyingparty-py
python3 -m venv .venv
```

#### Step 3: Activate the Virtual Environment

Linux/macOS

```shell
. .venv/bin/activate
```

Windows

```shell
. .venv\Scripts\Activate
```

#### Step 4: Upgrade pip

Install or upgrade _pip_

```shell
python -m pip install --upgrade pip
```

#### Step 5: Install Dependencies

Install Flask and other dependencies in virtual environment

```shell
pip install -r requirements.txt
```

#### Step 6: Configure the Application

The application is configured through a *.env* file in the project root. Create it by copying the template [.env.sample](.env.sample):

```shell
cp .env.sample .env
```

Then fill in the following variables. Variables left empty don't fall back to a default value, and some of them (e.g., `DB_PORT`) prevent the application from starting.

- **FLASK_RUN_PORT**: Port where the Relying Party runs (e.g., 5001).
- **SECRET_KEY**: A secure, random secret key used for session management and signing.
- **ACCESS_CERTIFICATE_KEY_SOURCE**: `pem` to use separate key and certificate files, or `p12` to use the .p12 file directly. (See: [Register Relying Party and Retrieve Key Pair and Certificate](#register-relying-party-and-retrieve-key-pair-and-certificate))
- **ACCESS_CERTIFICATE_PRIVATE_KEY_PATH**: Path to the private key file (e.g., certificates/sk.key). Required for `pem`.
- **ACCESS_CERTIFICATE_PATH**: Path to the certificate file (e.g., certificates/RP_CERT.crt). Required for `pem`.
- **ACCESS_CERTIFICATE_CA_PATH**: Path to the CA certificate file (e.g., certificates/CA_CERT.crt). Required for `pem`.
- **ACCESS_CERTIFICATE_P12_PATH**: Path to the .p12 file. Required for `p12`.
- **ACCESS_CERTIFICATE_PRIVATE_KEY_PASSWORD**: Password of the private key or .p12 file (if applicable).
- **SERVICE_SCHEME**: `http` or `https`.
- **SERVICE_DOMAIN**: The domain or DNS name of your service, without the scheme or path. It must match the DNS name in the certificate.
- **SERVICE_BASE_ENDPOINT**: Base path of the service. Use `/rp`, which the session cookie and static files depend on.
- **WALLET_TESTER_URL**: URL of the wallet tester, a web service that behaves like the EUDI Wallet. Only needed to sign with the wallet tester.
- **SAMPLE_DOCUMENTS_FOLDER**: Folder with the documents available for signing (e.g., sample_docs).
- **LOGS_FOLDER**: Folder where the logs are stored (e.g., logs).
- **DB_HOST**: Database host (e.g., localhost, or `db` with Docker).
- **DB_PORT**: Database port (e.g., 3306).
- **DB_NAME**: Name of the database. (See: [Set up the Database](#set-up-the-database))
- **DB_USER**: Username for accessing the database. (See same reference as above.)
- **DB_PASSWORD**: Password for the database user. (See same reference as above.)
- **DB_ROOT_PASSWORD**: Password for the database root user. Only used with Docker.
- **DB_ENTRY_MAX_AGE_SECONDS**: Age, in seconds, after which stored requests and signed documents are deleted (e.g., 3600).

#### Step 7: Run the Application

Run the EUDI Wallet-Driven Relying Party application (on <http://localhost:5001/rp/>)

```shell
flask --app app run --port 5001
```

## Docker Deployment

You can also deploy the Wallet-Driven Relying Party using Docker in two ways:

- Use the pre-built image from GitHub Container Registry
- Build the Docker image locally from source

Note: Don't forget to [register the Relying Party](#register-relying-party-and-retrieve-key-pair-and-certificate) and to [clone the repository](#step-1-clone-the-repository). The database doesn't need to be set up manually.

### Requirements

- Docker
- Docker Compose

### Configure .env File

Create the *.env* file from [.env.sample](.env.sample), as described in [Step 6: Configure the Application](#step-6-configure-the-application). For Docker, make sure that:

- **DB_HOST** is `db`, the name of the database service in docker-compose.yml.
- **DB_PORT** is `3306`.
- **DB_ROOT_PASSWORD** is set.

### Configure docker-compose.yml

#### Use Pre-Built Image

To use the pre-built image from GitHub, modify your docker-compose.yml as follows:

```
services:
  walletdriven_relyingparty:
    image: ghcr.io/eu-digital-identity-wallet/eudi-srv-web-walletdriven-signer-relyingparty-py:latest
    container_name: walletdriven_relyingparty
    ...
```

#### Configure Certificate Volume

Ensure the container can access your key and certificate files by mounting the correct volume:

```
volumes:
   - ./certificates/:/app/certificates/
```
This maps your local ./certificates/ directory into the container's /app/certificates/ path.

Make sure the files created during [Register Relying Party and Retrieve Key Pair and Certificate](#register-relying-party-and-retrieve-key-pair-and-certificate) are present in this directory.

**Optional**: To avoid port conflicts, change the exposed port:

```
ports:
    - "5001:5001" # Change first 5001 if the port is already used
```

### Build and Run with Docker

To start the 'EUDI Wallet-Driven Relying Party' application as a Docker Container, run the command:
```shell
docker compose up --build
```