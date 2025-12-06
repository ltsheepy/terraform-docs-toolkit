# Example: Basic EC2 Instance

This example demonstrates using the Terraform AWS Documentation Toolkit.

## Setup

1. Add the toolkit as a submodule:
   ```bash
   git submodule add https://github.com/YOUR_USERNAME/terraform-docs-toolkit.git .terraform-docs
   ```

2. Include in your Makefile:
   ```makefile
   include .terraform-docs/Makefile.include
   ```

3. Generate documentation:
   ```bash
   make docs
   ```

## What Gets Generated

- `README.md` - Updated with costs and resources
- `SECURITY.md` - Security and compliance report
- `architecture.png` - Visual diagram
- `architecture-metadata.json` - Resource inventory
