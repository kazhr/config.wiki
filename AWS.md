## セットアップ
- 初期設定
```
$ aws configure
AWS Access Key ID [None]: 
AWS Secret Access Key [None]: 
Default region name [None]: ap-northeast-1
Default output format [None]: json
```

## vpc
- 作成
```
$ VpcId=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16| jq -r '.Vpc.VpcId')
```
  - 結果を出力する場合
```
$ VpcId=$(aws ec2 create-vpc --cidr-block 10.0.0.0/16| tee >(jq -r '.Vpc.VpcId') 1>&2)
```
- タグ付け
```
$ VpcName=
$ aws ec2 create-tags --resources ${VpcId} --tags Key=Name,Value=${VpcName}
```

### インターネットゲートウェイ
- 作成
```
$ InternetGatewayId=$(aws ec2 create-internet-gateway| jq -r '.InternetGateway.InternetGatewayId')
```
- アタッチ
```
$ aws ec2 attach-internet-gateway --internet-gateway-id ${InternetGatewayId} --vpc-id ${VpcId}
```

### サブネット
- 作成
```
$ REGION='ap-northeast-1'
$ AZ='a'
$ CIDR='10.0.1.0/24'
$ SubnetId=$(aws ec2 create-subnet --vpc-id ${VpcId} --cidr-block ${CIDR} --availability-zone "${REGION}${AZ}"| jq -r '.Subnet.SubnetId')
```
- タグ付け
```
$ SubnetName=
$ aws ec2 create-tags --resources ${SubnetId} --tags Key=Name,Value=${SubnetName}
```

### ルートテーブル
- ID取得
```
$ RouteTableId=$(aws ec2 describe-route-tables| jq -r '.RouteTables[] | select(.VpcId=="'${VpcId}'").RouteTableId')
```
- テーブル設定
```
$ aws ec2 create-route --route-table-id ${RouteTableId} --destination-cidr-block 0.0.0.0/0 --gateway-id ${InternetGatewayId}
```
- サブネット紐づけ
```
$ aws ec2 associate-route-table --route-table-id ${RouteTableId} --subnet-id ${SubnetId}
```

- セキュリティグループ


## EC2
### キーペア
- 作成
```
$ mkdir ~/.ssh
$ chmod 700 ~/.ssh
$ MyKeyPair=
$ aws ec2 create-key-pair --key-name ${MyKeyPair} --query 'KeyMaterial' --output text > ~/.ssh/${MyKeyPair}.pem
$ chmod 400 ~/.ssh/${MyKeyPair}.pem
```
- 表示
```
$ aws ec2 describe-key-pairs --key-name ${MyKeyPair}
```
- 削除
```
$ aws ec2 delete-key-pair --key-name ${MyKeyPair}
```

### セキュリティグループ
- 作成
```
コンソールでやった
```

### インスタンス
- 起動
```
$ ImageId='ami-00f045aed21a55240'
$ InstanceType='t2.micro'
$ SecurityGroupIds=
$ aws ec2 run-instances --image-id ${ImageId} --instance-type ${InstanceType} --security-group-ids "${SecurityGroupIds}" --subnet-id ${SubnetId} --associate-public-ip-address --key-name ${MyKeyPair} 
```