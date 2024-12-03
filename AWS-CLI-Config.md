
    pip install awscli or brew install awscli
    aws --version
    aws configure set aws_access_key_id $aws_access_key_id
    aws configure set aws_secret_access_key $aws_secret_access_key
    aws configure set default.region us-east-1
    aws sts get-caller-identity
