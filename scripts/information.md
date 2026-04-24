Bronze Bucket Name: yt-data-pipeline-bronze-april2026
Silver Bucket Name: yt-data-pipeline-silver-april2026
Gold Bucket Name: yt-data-pipeline-gold-april2026
Script Bucket: yt-data-pipeline-scripts-april2026

SNS ARN: arn:aws:sns:us-east-1:953742236802:yt-data-pipeline-alerts:4fe464b8-65a2-4db2-b199-74d4c2bd0733

Databases:
Glue Bronze: yt-pipeline-bronze-dev
Glue Silver: yt-pipeline-silver-dev
Glue Gold: yt-pipeline-gold-dev

--bronze_database            yt-pipeline-bronze-dev
--bronze_table               raw_statistics
--silver_bucket              yt-data-pipeline-silver-april2026
--silver_database            yt-pipeline-silver-dev
--silver_table               clean_statistics

--silver_database            yt-pipeline-silver-dev
--gold_bucket                yt-data-pipeline-gold-april2026
--gold_database              yt-pipeline-gold-dev