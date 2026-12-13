# Cuspydo — Infrastructure Migration & CI/CD Troubleshooting

**Date:** December 12, 2026  
**Project:** Cuspydo Discord Bot  
**Status:** Migration and deployment successful
**Status:** Migration completed successfully — TOR1 decommissioned.

## 1. Objective

Migrate the Cuspydo Discord bot from DigitalOcean's Toronto data center (TOR1) to San Francisco (SFO3) to bring the infrastructure closer to its users while preserving application functionality, data and automated deployments.

## 2. Technical Environment

| Technology | Purpose |
|---|---|
| DigitalOcean Droplet | Cloud infrastructure |
| Debian 12 | Linux operating system |
| Python | Discord bot development |
| systemd | Service management |
| Git & GitHub | Version control |
| GitHub Actions | CI/CD pipeline |
| SSH | Remote server access |
| rsync | Application file deployment |

## 3. Migration Process

1. Inspected the existing Droplet, storage and running services.
2. Verified automatic application startup through systemd.
3. Gracefully shut down the Toronto server.
4. Created an 8.45 GB snapshot and transferred it to SFO3.
5. Provisioned a new Droplet using the snapshot.
6. Verified application startup and tested all seven selected Discord commands.
7. Verified automated GitHub Actions deployments and runtime data persistence.
8. Successfully decommissioned the original TOR1 Droplet after completing all validation checks.


## 4. Challenges and Solutions

| Challenge | Solution |
|---|---|
| Divergent Git branches | Merged local and remote commits while preserving commit history. |
| Automated deployments stopped working | Identified the GitHub Actions workflow and updated the `DROPLET_HOST` secret with the new server IP. |
| rsync deployment syntax error | Corrected a missing backslash in the deployment workflow. |
| Potential runtime data loss | Added `todos.json` to `.gitignore` and rsync exclusions. |

## 5. Deployment Architecture

Local development → GitHub → GitHub Actions → SSH/rsync → DigitalOcean SFO3 → systemd → Discord Bot

## 6. Results

- Successfully migrated the application from TOR1 to SFO3.
- Verified all Discord commands and to-do list functionality.
- Restored automated CI/CD deployments.
- Successfully deployed and verified new application code.
- Protected persistent runtime data during deployments.
- Successfully decommissioned the original Toronto Droplet.
- Retained the migration snapshot for disaster recovery.

## 7. Skills Demonstrated

- Cloud infrastructure migration
- Linux administration
- Backup and disaster recovery
- Git version control
- CI/CD pipeline troubleshooting
- SSH authentication and secrets management
- Application deployment and validation

## Conclusion

This project demonstrated a practical infrastructure migration and the troubleshooting required to restore an automated deployment pipeline on a live application.