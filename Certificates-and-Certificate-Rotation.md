- [[Curriculum]] > [[Quick Reference Guides and Ecosystem]] > [[Certificates and Certificate Rotation]]
- 
- [What is a CA?](https://www.ssl.com/faqs/what-is-a-certificate-authority/)
    - > A **certificate authority (CA)**, also sometimes referred to as a **certification authority**, is a company or organization that acts to validate the identities of entities (such as websites, email addresses, companies, or individual persons) and bind them to cryptographic keys through the issuance of electronic documents known as **digital certificates**.
    - Much of our code, however, takes it one step further and implements [Mutual TLS](https://www.docusign.com/blog/dsdev-mutual-tls-stuff-know), where the server also authenticates the client. Also, we generally either self-sign certificates in place of using an established CA or use [Let's Encrypt](https://letsencrypt.org/) to get a free one.

- How to generate and add new credentials in CredHub for the specific environment

    - Use the following instruction for creating new credentials like passwords, users, certificates, certificate authorities, ssh keys, RSA keys, and arbitrary values (strings and JSON blobs) in the CredHub. For more information about CredHub API see [here](https://docs.cloudfoundry.org/api/credhub/version/2.9/)
        - For creating new CA certificates, first of all, need login to the CredHub and for the specific environment need to export the appropriate variables like the following example:
            - `export BOSH_ENV_NAME=corning`
            - `export BOSH_CLIENT=ops_manager`
            - `export BOSH_ENVIRONMENT=10.0.0.5`
            - `export BOSH_CLIENT_SECRET=qXK3dlRXylyv3lbR0Wj5gSWNPKUTUM0-export BOSH_CA_CERT=/var/folders/cert`
            - `export BOSH_ALL_PROXY="ssh+socks5://myeghiazarya@104.197.164.220:22?private-key=/var/folders/id_rsa"`
            - `export CREDHUB_SERVER="${BOSH_ENVIRONMENT}:8844"`
            - `export CREDHUB_PROXY="${BOSH_ALL_PROXY}"`
            - `export CREDHUB_CLIENT="${BOSH_CLIENT}"`
            - `export CREDHUB_SECRET="${BOSH_CLIENT_SECRET}"`
            - `export CREDHUB_CA_CERT="${BOSH_CA_CERT}"`
        - Then call CredHub API to show all certificates: 
            - `credhub curl -p "/api/v1/certificates" -X GET | jq . `
        - For creating and applying appropriate credentials follow 4-8 points in the following document: [Generate and Add a CA Certificate](https://docs.pivotal.io/p-mysql/2-5/prepare-tls.html#provide-generate-pcf)
        - Click `Review Pending Changes` in Ops Manager
        - Enable the checkboxes for tiles
        - Click `Apply Changes`
