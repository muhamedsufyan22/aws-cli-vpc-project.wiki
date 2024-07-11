
## DESCRIBE ALL VPCs

We can describe the VPCs using aws cli as shown below:

```root@AD-LAPHP-12:~# aws ec2 describe-vpcs```

Output:
```
{
    "Vpcs": [
        {
            "CidrBlock": "172.31.0.0/16",
            "DhcpOptionsId": "dopt-0627acda2b29c84c0",
            "State": "available",
            "VpcId": "vpc-0a723d74e34db082f",
            "OwnerId": "851725362140",
            "InstanceTenancy": "default",
            "CidrBlockAssociationSet": [
                {
                    "AssociationId": "vpc-cidr-assoc-03065047b08fa7b66",
                    "CidrBlock": "172.31.0.0/16",
                    "CidrBlockState": {
                        "State": "associated"
                    }
                }
            ],
            "IsDefault": true
        }
    ]
}
```

