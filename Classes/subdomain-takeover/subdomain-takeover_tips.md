# Subdomain Takeover — Tips

1 tips, payloads and methodology notes.

## Unbounce takeovers pay without claiming - the subscription price is an accepted PoC limitation

Standard takeover sweep: dig <sub> for CNAME records, check the target against the 'Can I Take Over XYZ' GitHub table, and run nuclei's takeover templates as a fast pre-filter (double-check manually - tools produce false positives). Practical reporting tactic: for CNAMEs pointing at unbouncepages.com, you do NOT need to actually claim the subdomain - the required subscription costs $100-$150, so simply report the dangling CNAME with a PoC that names the service and states the price makes an actual takeover difficult; programs still pay (an easy first bounty). Azure variant: CNAMEs ending in .cloudapp.net or .azurewebsites.net are claimable by logging into your own Azure account and registering the name. Also mine old reports and Google for alternative CNAME patterns of the same services.

> Source: https://tanishqshahsays.medium.com/mastering-subdomain-takeovers-c9a531fe5d3b
