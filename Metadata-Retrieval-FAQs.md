## Metadata retrieval can sometimes be a little complex...

## Salesforce Metadata Organization Guidelines

### Core Principles
1. `./force-app` is for **custom metadata only**
   - No third-party package components<sup><a href="#fn1">1</a></sup>
   - No Salesforce-generated metadata<sup><a href="#fn2">2</a></sup>
   - No standard metadata<sup><a href="#fn3">3</a></sup>

2. `./force-app` contents must meet **both** criteria:
   - Intended for production deployment
   - Supported by [Unlocked Packaging](https://developer.salesforce.com/docs/metadata-coverage/60)

### Directory Structure
This structure represents the generally preferred organization for CumulusCI projects. It can be customized through additional configuration in your cumulusci.yml file to match your project's specific needs.

```
.
├── datasets/               
│   ├── dev/                # Development-specific data
│   ├── qa/                 # QA-specific data
│   └── default/            # UAT-specific data
│
├── force-app/              # Custom metadata to be packaged
│
├── unpackaged/             
│   ├── config/
│   │   ├── dev/            # Development-specific metadata
│   │   ├── qa/             # QA-specific metadata
│   │   └── uat/            # UAT-specific metadata
│   │
│   ├── post/               # Dependencies needed after force-app 
│   │   ├── 01.sharing/     # subdirectories are optional & deployed in alphabetical order
│   │   └── 02.reports/      
│   │
│   └── pre/                # Dependencies needed before force-app (deployed in sequential order)
│       ├── 00.org_config/  # subdirectories are optional & deployed in alphabetical order
│       ├── 01.data_model/ 
│       └── 02.security/   
```

### Unsupported Metadata
For components not supported by Unlocked Packages or Metadata API:
1. Preferred: Redesign solution to use supported metadata types
2. Last resort: [Implement Custom CumulusCI Tasks](https://cumulusci.readthedocs.io/en/latest/config.html#add-a-custom-task), e.g.
    - `activate_named_credential.robot`
    - `generate_external_service_registration.apex`
    - `configure_experience_cloud.py`
    - `configure_connected_app.py`

### Best Practices
- Keep environment-specific configurations minimal
- Document dependencies clearly
- Maintain a clean separation between packaged and unpackaged components
- Regular validation against Metadata Coverage Report

---

<sup id="fn1">1</sup> Packaged metadata cannot be included in another package.<br>
<sup id="fn2">2</sup> Adds unnecessary overhead and causes silent failures—let Salesforce regenerate it in the target org.<br>
<sup id="fn3">3</sup> Salesforce periodically changes standard metadata definitions, which can break deployments.
