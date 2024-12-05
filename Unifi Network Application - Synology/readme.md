# Unifi Network Application - Synology

### Notes

Be weary of existing ports. `1900` has been commented out in the compose file.

### Instructions

1. Create the folders `db` and `appdata` like so:

```markdown
├── docker
│   ├── unifi
│   │   ├── db
│   │   ├── appdata
```

2. Upload/add the `init-mongo.js`
3. Create a new project with the name `unifi` and the respective path.
4. Selecting the source as 'Create docker-compose.yml', paste the contents of the `docker-compose.yml` and click 'Next'.
5. Wait a few minutes for the unifi-network-application to initialize, dashboard will be available on port 8443.

### After install

See the other (Generic) readmes for help.
