# Create Symmetric and Asymmetric Keys

## Objective

The **Create Symmetric and Asymmetric Keys** lab focused on implementing cryptographic key management using **Google Cloud Key Management Service (Cloud KMS)**. The primary objective was to create both symmetric and asymmetric encryption keys, understand their respective use cases, and explore how cloud-managed cryptographic keys protect sensitive data during storage and transmission. This hands-on exercise strengthened my understanding of encryption, key management, and cloud data protection.

### Skills Learned

- Understanding of symmetric and asymmetric cryptography.
- Experience creating encryption keys using Google Cloud KMS.
- Knowledge of Cloud Key Management Service (KMS).
- Ability to configure key rings and encryption keys.
- Understanding of key protection levels and key rotation policies.
- Experience implementing encryption best practices for cloud environments.

### Tools Used

- Google Cloud Platform (GCP)
- Google Cloud Key Management Service (Cloud KMS)
- Google Cloud Console
- Cryptographic Key Rings
- Symmetric Encryption
- Asymmetric Encryption

## Steps

### Step 1: Create a Key Ring

Created a dedicated **Key Ring** within Google Cloud KMS to securely organize and manage cryptographic keys. Configured the key ring in the designated regional location to align with cloud security and compliance best practices.

---

### Step 2: Generate a Symmetric Encryption Key

Created a **Software-protected Symmetric Key** configured for encryption and decryption operations. Defined key rotation settings to support secure key lifecycle management and reduce long-term cryptographic risk.

---

### Step 3: Configure Key Properties

Reviewed and configured the key's purpose, protection level, generated key material, and automatic rotation policy. These settings help ensure secure storage and effective management of encryption keys throughout their lifecycle.

---

### Step 4: Create an Asymmetric Encryption Key

Generated a **Software-protected Asymmetric Key** using Google Cloud KMS. Configured the key for asymmetric decryption operations, enabling secure public-key cryptography for scenarios requiring stronger key exchange and identity verification.

---

### Step 5: Verify Key Deployment

Verified that both the symmetric and asymmetric keys were successfully created within the Key Ring. Confirmed that each key was configured with the appropriate purpose, algorithm, and protection level according to security best practices.

---

### Step 6: Complete the Lab

Successfully created and managed cryptographic keys using Google Cloud Key Management Service, validated the configurations, and completed all required lab objectives.

## Lab Completion

**Ref 1: Google Cloud Skills Boost Lab Completion**

![Lab Completion](images/lab-completion.png)

*Assessment Score: **100%** — Successfully created and managed symmetric and asymmetric cryptographic keys using Google Cloud Key Management Service (Cloud KMS).*

## Key Takeaway

This lab provided practical experience with cloud-based cryptographic key management using **Google Cloud KMS**. Creating and managing symmetric and asymmetric encryption keys is fundamental to protecting sensitive data, securing communications, enabling encryption at rest and in transit, and implementing enterprise-grade cloud security controls.
```
