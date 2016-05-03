###Nova:
#####Status life cycle: None

#####State life cycle:

#####Event life cycle:
- compute.instance.update
- compute.instance.create.start
- compute.instance.update
- compute.instance.create.end
- compute.instance.exists
- compute.instance.delete.start
- compute.instance.delete.end
- compute.instance.exists - Can happen in the audit period in which the instance was deleted

###Glance
#####Status life cycle:
#####State life cycle 
#####Event life cycle
-image.upload
-None+
-image.delete

### Cinder
#### Need to enable audits and set audit interval in configuration
#### Need to set periodic job to run cinder-usage-audit
##### Status life cycle:
##### State life cycle:
##### Event life cycle:
- volume.create.start
- volume.create.end
- volume.exists
- volume.delete.start
- volume.delete.end
- volume.exists - Can happen in the audit period in which a delete happened.