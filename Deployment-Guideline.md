# Before deployment
Test the most recent master branch locally.
Do not begin any deployment until master branch is stable.
Do not merge or commit to master when someone is deploying.

# Deployment
1. SSH into host environment as `rails` (contact Mona for login credentials) `ssh <user>@<server>`
2. Change to project root directory `cd ~/rails_project`
3. Make a note of the commit hash of most recent commit locally `git log`
4. Pull changes from repository `git pull --rebase origin master`
5. Merge any necessary conflicts, push any merges to master
6. Install any new dependencies `RAILS_ENV=production bundle update` then `RAILS_ENV=production bundle install`
7. Run any pending migrations `RAILS_ENV=production rails db:migrate`
8. Precompile any new assets `RAILS_ENV=production rails assets:precompile`
9. Run test suite `rails test` to ensure there are no regressions
- If there are then revert to the last stable commit noted in step (3) `git reset --hard <commit_hash>`
- If database migrations were added, you may need to revert those explicity
- If you reverted, rerun steps (7) through (10)
(Don't perform the next step until you know for sure the app is stable)
10. Restart application server `sudo systemctl restart unicorn.service`

# Adding Services
If you are adding a feature that requires a new service, create an installation guideline for deployment and send it to the person responsible for deployment.

# Editing Production Data
If your change requires modifying existing data in production, create an SQL script to do this and send it to the person responsible for deployment.

# Debugging Production Issues
The following logs are good places to start if an error occurs:
- Application Log `tail -n 100 ~/rails_project/log/production.log`
- Application Server `sudo tail -n 100 /var/log/unicorn/unicorn.log`
- Web Server `sudo tail -n 100 /var/log/nginx/access.log`
- Web Server Errors `sudo tail -n 100 /var/log/nginx/error.log`