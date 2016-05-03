###Nova:
#####Status life cycle:
Resource metadata does not have a status field. Use state instead.

#####State life cycle:
- building
- active
- resized
- deleted

#####Event life cycle:
- compute.instance.update
- compute.instance.create.start
- compute.instance.update
- compute.instance.create.end
- compute.instance.exists - periodic sampling
- compute.instance.delete.start
- compute.instance.delete.end
- compute.instance.exists - Can happen in the audit period in which the instance was deleted

###Glance

#####Status life cycle:
- active
- deleted

#####State life cycle:
Resource metadata does not have a 'state' field.

#####Event life cycle
- image.upload
- None - periodic sampling may not have an event type
- image.delete

### Cinder
#### Need to enable audits and set audit interval in configuration
#### Need to set periodic job to run cinder-usage-audit

##### Status life cycle:
- creating
- active
- deleting
- deleted

##### State life cycle:
Resource metadata does not have a 'state' field.

##### Event life cycle:
- volume.create.start
- volume.create.end
- volume.exists - Periodic sampling
- volume.delete.start
- volume.delete.end
- volume.exists - Can happen in the audit period in which a delete happened.