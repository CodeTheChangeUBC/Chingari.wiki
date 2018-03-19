# Before deployment
Test the most recent master branch locally.
Do not begin any deployment until master branch is stable.
Do not merge or commit to master when someone is deploying.

# Deployment
1. SSH into host environment (contact Jimmy for login credentials) `ssh <user>@<server>`
2. Change to project root directory `cd ~/rails_project`
3. Make a note of the commit hash of most recent commit locally `git log`
4. Shutdown application server `sudo systemctl stop unicorn.service`
5. Pull changes from repository `git pull --rebase origin master`
6. Merge any necessary conflicts, push any merges to master
7. Install any new dependencies `bundle update && bundle install`
8. Run any pending migrations `rails db:migrate`
9. Precompile any new assets `rails assets:precompile`
10. Run test suite to ensure there are no regressions
- If there are then revert to the last stable commit noted in step (3) `git reset --hard <commit_hash>`
- If database migrations were added, you may need to revert those explicity
- If you reverted, rerun steps (7) through (10)
11. Start application server `sudo systemctl start unicorn.service`

# Adding Services
If you are adding a feature that requires a new service, create an installation guideline for deployment and send it to the person responsible for deployment.

# Editing Production Data
If your change requires modifying existing data in production, create an SQL script to do this and send it to the person responsible for deployment.

# Debugging Production Issues
The following logs are good places to start if an error occurs:
- Application Log `tail ~/rails_project/log/production.log`
- Application Server `tail /var/log/unicorn/unicorn.log`
- Web Server `tail /var/log/nginx/access.log`
- Web Server Errors `tail /var/log/nginx/access.log`