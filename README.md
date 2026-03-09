# Secure MariaDB Backups on Kubernetes with Kanister and Vault

This project demonstrates a **secure backup and restore workflow for MariaDB running on Kubernetes** using Kanister Blueprints.

The solution performs **encrypted backups before storing them in S3-compatible object storage**, ensuring sensitive database data is never stored in plaintext.

The project is designed as a **production-style DevOps example** showcasing Kubernetes automation, secure data handling, and backup orchestration.

---

# Architecture

Backup workflow:

1. Kanister ActionSet triggers a backup job
2. mysqldump exports MariaDB databases
3. Database dump is compressed using gzip
4. SHA256 checksum is generated for integrity verification
5. The dump is encoded and encrypted using Vault Transit
6. The encrypted backup is stored in S3-compatible object storage
7. The checksum is stored alongside the backup

Restore workflow:

1. Encrypted backup is retrieved from object storage
2. Vault Transit decrypts the backup
3. Backup is decoded and decompressed
4. The database is restored to MariaDB

---

# Technologies Used

- Kubernetes
- Kanister Blueprints
- MariaDB
- HashiCorp Vault (Transit Engine)
- S3-compatible Object Storage
- Bash
- mysqldump
- SHA256 checksum verification

---

# Custom Kanister Utility Image

To execute the backup and restore operations, this project uses a custom container image built on top of the Kanister tools image.

The base image from Kanister does not include all utilities required for this workflow, so it was extended to include additional tools used during backup and restore operations.

The custom image includes:

- mysqldump for exporting MariaDB databases
- mysql client for restore operations
- jq for parsing JSON responses from HashiCorp Vault

This ensures that the Kanister job container has all required utilities to perform:

- database dump
- encryption requests to Vault
- restore operations

The Dockerfile used to build this image is available in the repository:

```bash
docker/Dockerfile
```

# Repository Structure

```bash
kanister-mariadb-encrypted-backup
│
├── blueprint/
│   └── maria-blueprint.yaml
│
├── actions/
│   └── backup-actionset.yaml
│
├── config/
│   ├── profile.yaml
│   ├── secrets-example.yaml
│   └── vault-backup-secrets-example.yaml
│
├── docker/
│   └── Dockerfile
│
└── README.md
```

### Files

**ActionSet**

Triggers backup jobs on the target MariaDB StatefulSet.

**Blueprint**

Defines the Kanister backup, restore, and delete operations.

**Profile**

Defines the object storage configuration used to store backups.

**Secrets Example**

Template showing how S3 credentials should be configured.

---

# Security Features

This implementation includes several security best practices:

### Encryption

Backups are encrypted using **Vault Transit Engine** before being stored in object storage.

### Data Integrity

A **SHA256 checksum** is generated and stored alongside the backup to ensure backup integrity.

### Secret Management

Sensitive values such as:

- database passwords
- Vault tokens
- object storage credentials

are managed through **Kubernetes Secrets**.

No secrets are stored in this repository.

---

# Prerequisites

Before using this project you need:

- Kubernetes cluster
- Kanister installed
- MariaDB deployed as a StatefulSet
- Access to an S3-compatible object storage
- HashiCorp Vault Transit engine configured

---

# How Backup Works

The backup phase performs the following steps:

1. Retrieve MariaDB root credentials from Kubernetes Secret
2. Identify databases excluding system schemas
3. Perform mysqldump
4. Compress the dump using gzip
5. Generate SHA256 checksum
6. Encode and encrypt the dump using Vault Transit
7. Store encrypted backup in object storage

---

# Restore Process

The restore phase:

1. Downloads the encrypted backup
2. Decrypts it using Vault Transit
3. Decodes and decompresses the dump
4. Restores the database using mysql

---

# Example Usage

Trigger a backup using:

```bash
kubectl apply -f actions/backup-actionset.yaml
```

Kanister will create a job that performs the backup process.

---

# Disclaimer

All sensitive configuration values such as credentials, tokens, and endpoints have been removed from this repository.

Users must configure their own:

- S3 object storage
- Vault Transit engine
- Kubernetes Secrets

before running this project.

# Author

Rania Rhaiem  
DevOps Engineer – Kubernetes / Cloud / Infrastructure Automation