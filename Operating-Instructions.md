## User Administration

### Approving New Users

New user approvals are done through the SSH console using the following command:
```
console app:user:approve_bulk
```

This will iterate through each user proving the following options:
```
Smith, John - 12345678 - email@example.com
Please select an option (defaults to skip)
  [0] skip
  [1] approve serving member
  [2] approve retired member
  [3] approve guest
  [4] reject
 > 
```

The users are not processed until the end of the command.