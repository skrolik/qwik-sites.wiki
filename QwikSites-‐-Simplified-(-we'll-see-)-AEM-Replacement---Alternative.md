

# Licensing 
Looks like EUPL 1.2 Should be OK for my needs, I'm in EU and I would like to protect this code from closing/stealing, force publishing fixes but allow companies to use it commercially and allow other companies to deploy it for their Customers.

# Reasoning

**SADLY AEM IS DYING**
 
As AEM developer for past few years I observe decreasing amount of AEM based projects on market.
There are few reasons behind that 

- Adobe pricing for licenses - it is expensive

- Strong push to Cloud - only special cases can remain on-prem, everyone else is forced to migrate to lates AEMasCS, not everyone is happy of that, not everyone can afford that, been a part of deployments where customer setup their own CDN in front of Adobe one to reduce deployment costs.

- Common lie that AEM with its Core Components is no-code or minimal code solution - Java developers are/were expensive, good AEM developers even more, been a part of project that successfully migrated from something to AEM and then when Customer realized amount of expenses that they have to take migrated off-AEM to something else - it was too expensive for them.

Thankfully we've got open source Apache Sling - that is AEM 'light' and we can work with it.

# Project Goals
- Use Sling Features - HTL, well established development approach
- Keep same rich WYSIWYG experience for Content Authors
- Drop less used features e.g. projects, blueprints
- Sites module with MSM, I18n OOTB, Components, Pages etc.
- Drop dynamic templates - its a bad direction - figure out some kind of way of having content policies remain as part of code
- modern replacement for Coral UI - CoralUI is closed source but I will try to find some alternatives
- Simplified DAM, separate application, REST accessed, mixed Folder/JCR based, metadata - JCR, binary - Files, Renditions without workflows, globally configured, browser, GUI, property editor, property profiles, maybe ClamAV support, binaries shared using shared folder
- Stick to Author - nPublish model, implement replication, reverse replication ( that should be avoided but still possible where needed )
- Figure out dispatcher replacement - I think mod_proxy should be sufficient, figure out cache invalidation mechanism apart from TTL
- Implement packaging interface, repository browser and editor
- Groovy Console is a must I think

# Simplified Architecture diagram

 