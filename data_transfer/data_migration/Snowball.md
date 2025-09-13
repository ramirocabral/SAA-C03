![[Pasted image 20221031104435.png]]

- Highly secure, portable devices to collect and process data at the **edge**, and **migrate data into and out of AWS**.
- Use OpsHub to manage your Snow devices.
- Two kinds:
  - **Storage Optimized**.
  - **Compute Optimized**.

---

- **Snowball cannot import to Glacier directly**.
- Must use [[S3]] first, in combination with a S3 lifecycle policy.

## Snowcone

- Smaller device, portable.
- Migrate up to 8TB of data.
- Can use [[DataSync]] for online data transfer.