# Before deployment
Test the most recent master branch locally.
Do not begin deployment until master branch is stable

# Deployment
1. SSH into host environment (contact Jimmy for login credentials) `ssh <user>@<server>`
2. Change to project root directory `cd ~/rails_project`
3. Shutdown application server `sudo systemctl stop unicorn.service`
4. Pull changes from repository `git pull --rebase origin master`
5. Merge any necessary conflicts
6. Install any new dependencies `bundle update && bundle install`
7. Run any pending migrations `rails db:migrate`
8. Precompile any new assets `rails assets:precompile`
9. Run test suite to ensure there are no regressions (There shouldn't be)
10. Start application server `sudo systemctl start unicorn.service`