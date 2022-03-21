# First Pass

## Our program should:
- [ ] Expose an RPC that accepts a block of CreatorInfo and stores it into a CreatorAccount
- [ ] Expose an RPC that accepts a benefit description and stores it into a BenefitDescriptionAccount

### Rough CreatorInfo types:
```
pubkey: PubKey,
name: string,
description: string<limit 420 chars>,
numBenefits: number,
```

### Rough BenefitDescription types:
```
description: string<limit 420 chars>,
creator: PubKey,
```

_The names and character limits are just suggestions, you can use whatever_ 😄

## A Creator should be able to:
- [x] Connect their wallet on our Home page
- [ ] If they are not a Creator yet, they can initiate a "Create [club/community/whatever]" flow
- [ ] Provide their name, description, and a list of benefits offered
- [ ] The create form will connect to an endpoint that stores their creator information, and an endpoint for storing each BenefitDescription
- [ ] If they DO have a page already, we should navigate them to their CreatorHub
- [ ] The Creator Hub should fetch the CreatorAccount with their info and display it [no styles necessary]    


# Creator Hub    


## Our program should:    
- [ ] Expose an RPC that allows updating of Creator accounts
- [ ] Expose an RPC that allows updating of Benefit accounts

## A Creator should be able to:    
- [ ] Connect their wallet if they try accessing their hub without being connected    
- [ ] View the number of subscribers, monthly revenue, list of Benefits, Creator account name, and Creator account description
- [ ] Edit their list of Benefits, Creator account name, and Creator account description
- [ ] Navigate to their feed where they can make posts to update their subscribers
- [ ] Navigate to view other pages of Creators they are subscribed to
