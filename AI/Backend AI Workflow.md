## Setup  
  
Install [mattpocock/skills](https://github.com/mattpocock/skills)  
and [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/blob/main/INSTALL.md)  
plugins.  

## Planning  
  
1. Use `/grill-me` to plan the implementation. 
2. When frontier is settled, publish the conversation as the resulting spec (`/to-spec`) in Jira. 
3. Run "`/to-tickets` as plain `.md` files in `/docs/spec-tickets/<JIRA-ID>/`, and commit" to create technical artefacts.
   that would be used for implementation, and that would be read by the reviewer.

## Implementation

In a fresh agent session, run the following prompt, substituting `<JIRA-LINK>`:  
  
```md  
/mattpocock-skills:implement the specification: <JIRA-LINK>  
  
The implementation MUST adhere to Agent Rules specified in AGENTS.md.  
Fulfill the tickets from `/docs/spec-tickets/<JIRA-ID>/` one by one, making a commit per ticket.  
  
Besides the final review, run intermediary code reviews (effort: low/medium) after each commit in the background.  
  
Upon completion, open an MR against `develop` (assignee: me, reviewer: last active reviewer), and  
remind me to ping the reviewer with the MR link.  
```
