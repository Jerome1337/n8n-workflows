# n8n Workflows

A collection of my personal n8n workflows for automation and integration tasks.

## Overview

This repository contains various n8n workflow configurations that can be imported and used in your n8n instance.

## Workflows

- **GA_Report.json** - Google Analytics reporting workflow

## Usage

1. Import the desired workflow file into your n8n instance
2. Configure the necessary credentials and parameters
3. Activate the workflow

## Requirements

- n8n instance (self-hosted or cloud)
- Appropriate API credentials for the services used in each workflow

## Installation

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd n8n-workflows
   ```

2. Import workflows into n8n:
   - Open your n8n interface
   - Go to Workflows
   - Click "Import from File"
   - Select the desired workflow JSON file

## Contributing

1. Export your workflow from n8n as JSON
2. Add it to the `workflows/` directory
3. Update this README with a description
4. Submit a pull request

## License

MIT License
