Refer to [Contribution Guide](https://github.com/activemerchant/active_merchant/wiki/Contributing).

### David's tips.

We're using a fork of an older version, because we have an old version of Ruby. 

So once we've made an update for our own use, we can:
1. create new branch from `upstream/master`
2. Use Ruby >= 2.5 (`rbenv 2.5.8`)
3. `bundle install`
4. `cherry-pick` [39e960f remote tests fix](https://github.com/activemerchant/active_merchant/pull/3979/commits/39e960f2549a02d969f660c5866fc743632fc48a) if it hasn't already been merged
5. `cherry-pick --no-commit` the new commit(s)
6. run any relevant tests
    * `rake test TEST=test/unit/gateways/secure_pay_au_test.rb`
    * `rake test TEST=test/remote/gateways/remote_secure_pay_au_test.rb`
9. `git commit`: 
    * Title: prefix with "SecurePayAU: "
    * Footer: append the test results
12. submit PR with prefix "SecurePayAU: "

Example: https://github.com/activemerchant/active_merchant/pull/3979