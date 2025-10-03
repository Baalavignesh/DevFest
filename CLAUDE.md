# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains a single-file Python script `cloud_cost_sweeper.py` that analyzes AWS resources for idle spend using AWS credentials from a `.env` file. The tool identifies underutilized or unused AWS resources and provides cost savings estimates.

## Architecture

The project is structured as a single module with the following key components:

- **Main entry point**: `analyze_billing()` function that orchestrates the analysis
- **Resource fetcher**: `AwsResourceFetcher` class that provides AWS API access with caching
- **Detection functions**: Individual detector functions for each resource type:
  - `_detect_unattached_volumes()` - EBS volumes not attached to instances
  - `_detect_idle_instances()` - EC2 instances with low CPU utilization or stopped state
  - `_detect_stale_snapshots()` - EBS snapshots older than 30 days
  - `_detect_idle_load_balancers()` - Load balancers with low request counts
  - `_detect_overprovisioned_dbs()` - RDS instances with low CPU utilization
  - `_detect_buckets_without_lifecycle()` - S3 buckets without lifecycle policies
  - `_detect_unused_public_ips()` - Unassociated Elastic IP addresses
- **Data structures**: `Finding` dataclass for standardized cost saving recommendations

## Dependencies

The script requires `boto3` for AWS API access. The dependency is imported dynamically with a helpful error message if not available.

## Running the Script

```bash
python3 cloud_cost_sweeper.py
```

The script expects a `.env` file in the current directory with AWS credentials:
```
AWS_ACCESS_KEY_ID=your_access_key
AWS_SECRET_ACCESS_KEY=your_secret_key
AWS_DEFAULT_REGION=us-east-1
```

## Cost Estimation Constants

The script includes hardcoded pricing constants for AWS services (defined at module level):
- `VOLUME_MONTHLY_RATES` - EBS volume types
- `INSTANCE_ONDEMAND_MONTHLY` - EC2 instance types
- `RDS_ONDEMAND_MONTHLY` - RDS instance types
- Individual service rates for ALB, Classic ELB, snapshots, S3, and Elastic IPs

## Output Format

The script returns a dictionary with:
- `totals`: Summary of findings count and estimated savings
- `resources`: List of Finding objects as dictionaries
- `checklist_md`: Markdown checklist of recommended actions
- `errors`: List of any errors encountered during analysis

## Development Notes

- No test framework is configured
- No build or lint commands are present
- The script is designed as a standalone analysis tool
- Error handling uses boto3's BotoCoreError and ClientError exceptions
- CloudWatch metrics are used for utilization analysis with 7-day lookback periods