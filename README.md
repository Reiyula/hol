# Human-Only License 1.0

The Human-Only License 1.0 (HOL-1.0) is a source-available license that permits human use, including commercial use, while withholding permission for AI systems to access or process the licensed material.

- **License text:** [LICENSE](./LICENSE)
- **Version:** 1.0
- **Custom license identifier:** `LicenseRef-HOL-1.0`
- **Classification:** Source-available; not an OSI-approved open-source license

## Scope

HOL-1.0 applies only to material expressly released under it. It can be used for source code, documentation, written works, research materials, digital assets, and datasets. Separately licensed third-party material remains subject to its own terms.

## Permissions and Restrictions

**Human use.** Individuals and organizations acting through individuals may use, inspect, copy, modify, distribute, and sell the licensed material, subject to the notice and redistribution requirements in the license.

**AI access and use.** The license does not authorize AI systems to read, ingest, execute, or otherwise process the material without separate written permission from the copyright holder. The restriction covers both training and inference, including local models, AI-assisted coding and review, and retrieval-augmented generation. It applies even when the model does not retain the input or train on it.

**Ordinary tooling and public hosting.** Browsers, compilers, CI systems, and backup tools are permitted when their use does not expose the material to AI. Merely publishing the material in a public repository or on a public website does not by itself violate the license or grant permission for AI access.

## Adoption

1. Copy [`LICENSE`](./LICENSE) into the project and replace `[YEAR]` and `[RIGHTSHOLDER]`.
2. Identify the material covered by HOL-1.0 and preserve notices for any separately licensed material.
3. Reference the license in project documentation and, where applicable, package metadata.

| Ecosystem | Example |
| --- | --- |
| npm | `"license": "SEE LICENSE IN LICENSE"` |
| Python (PEP 639) | `project.license = "LicenseRef-HOL-1.0"` and `project.license-files = ["LICENSE"]` |
| Cargo | `package.license-file = "LICENSE"` in place of `package.license` |

## Background

HOL-1.0 takes structural inspiration from [MITNC-1.0](https://github.com/the-shop/mitnc). Its restriction is based on use, not on the identity of a particular company or model provider.

This README is an overview. The terms in [`LICENSE`](./LICENSE) govern.
