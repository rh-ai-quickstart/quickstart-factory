# Preview the rendered Showroom guide

Use the quickstart's Showroom build target where available. Build from the current content and playbook so the preview includes the changes under review. If the order playbook reads a remote or another branch, use a temporary local playbook with `branches: HEAD` and the working checkout as its content source. Keep the order playbook available for its production build. [Antora content branches](https://docs.antora.org/antora/3.1/playbook/content-branches/)

Render two synthetic seats with different learner names. Check the generated introduction, architecture diagrams, navigation, and exercises. Compare guide links and Showroom tab substitutions with the matching chart renders, including the second seat's routes and projects. Use synthetic values in the rendered output, including any supplied credential fields.

Open the result before returning a clickable link to its entry page. Use a local preview the user can open, or an already authorized hosted preview. A local web server should listen on loopback. When the user is on a different host and has no forwarded preview, attach the complete static build with its assets for review. Record the build command, output location, preview link, and synthetic attributes in the handoff so the preview can be reproduced.
