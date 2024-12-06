# Rollback Deployment

This guide explains how to initiate a rollback deployment in CelerBuild when you need to revert to a previous version.

## When to Rollback

Common scenarios for rollback:
- Critical bugs in production
- Performance issues
- Data integrity problems
- Unexpected behavior

## Initiating a Rollback

1. Navigate to `Deployment/Applications`
2. Find the deployment you want to roll back to
3. Click the "Rollback" button
4. Fill in the required information:
- Title: Describe the rollback reason
- Description: Detail why rollback is necessary
5. Review the version information
6. Submit the rollback request

![image](https://github.com/user-attachments/assets/3ca12895-02e2-4526-a409-ffc9f3168e52)

![image](https://github.com/user-attachments/assets/efa18ab9-f19e-4679-bef6-536cdeddd9b3)





## Best Practices

### Before Rollback
- Verify the issue cannot be fixed with a forward deployment
- Identify the last known good version
- Document the reason for rollback

### During Rollback
- Monitor the rollback process
- Keep stakeholders informed
- Verify database compatibility

### After Rollback
- Verify system functionality
- Document the incident
- Plan for forward fixes

## Pro Version Features

Additional rollback features in Pro version:
- Automated database rollback
- Configurable approval process
- Detailed rollback analytics
- Custom rollback scripts