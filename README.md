Step by step process of reading API data and writing into S3 and creating the final tables:
1. read the APIs for media and visitors
2. create an IAM role to have S3 and CloudWatch access
3. create an S3 bucket with necessory sub folders.
4. create an AWS glue to read the data from APIs and write it into S3 (Data_Ingestion_In_Glue.txt)
5. create glue job and schedule it to run everyday.
6. transform it to the desired dim and fact tables for further analysis.

<img width="2484" height="324" alt="image" src="https://github.com/user-attachments/assets/36fdf172-7cb2-4fce-91de-9106bd294a4b" />
