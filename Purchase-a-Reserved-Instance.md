Identify Your Current Instance Specifications:
1. instance type = t2.large
2. Availability Zone = Asia acfic (Mumbai)
3. platform = Linux/UNIX
4. tenancy (shared or dedicated) = default
5. payemnt mode = No upfront
6. Offering class = Convertible


Purchase a Reserved Instance Databse:
1. Class = db.t3.small
2. Engine = MariaDB
3. Region & AZ = ap-south-1c



1. Navigate to the EC2 Dashboard in the AWS Management Console
2. In the left sidebar, under 'Limits', click on 'Reserved Instances'
3. Review your current Reserved Instances usage and limits for the specific instance types in the region
4. If you need to increase your quota:
   - Click on 'Request increase' next to the specific instance type limit you want to raise
   - Fill out the quota increase request form, providing justification for the increase
   - Submit the request and wait for AWS to review and approve it
5. If you don't want to increase your quota:
   - Consider purchasing Reserved Instances for a different instance type that hasn't reached its limit
   - Or, review your current Reserved Instance usage and consider modifying or selling unused reservations
6. Once your quota has been increased or you've made necessary adjustments:
   - Return to the Reserved Instances page
   - Attempt to purchase the desired Reserved Instances again
7. If you still encounter issues, contact AWS Support for further assistance