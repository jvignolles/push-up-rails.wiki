# 1. Créer son bucket

Création de bucket : le nom ne peut comporter que des lettres minuscules, chiffres, points `.`, tirets `-` et underscores `_` ; avec de petites contraintes du genre commencer / finir par une lettre ou un chiffre.

Attention, un bucket n’est pas transférable, on peut le copier sur un autre compte mais il risque de falloir changer le nom du bucket.

Pour les détails :
http://docs.aws.amazon.com/AmazonS3/latest/dev/BucketRestrictions.html

# 2. Configurer son bucket

## 2.1. Éditer le bucket

Cliquer sur la petite loupe :
https://console.aws.amazon.com/s3/home?region=eu-west-1

## 2.2. Bucket Policy

Dans "Permissions", cliquer sur "Add bucket policy" et renseigner avec ("pamela" étant ici le nom du bucket et le nom de domaine) :

```
{
	"Version": "2008-10-17",
	"Id": "MainPolicy",
	"Statement": [
		{
			"Sid": "AllowPublicRead",
			"Effect": "Allow",
			"Principal": {
				"AWS": "*"
			},
			"Action": "s3:GetObject",
			"Resource": "arn:aws:s3:::pamela/*"
		},
		{
			"Sid": "AllowWrite",
			"Effect": "Allow",
			"Principal": {
				"AWS": "*"
			},
			"Action": [
				"s3:DeleteObject",
				"s3:PutObject"
			],
			"Resource": "arn:aws:s3:::pamela/*",
			"Condition": {
				"StringLike": {
					"aws:Referer": [
						"http://pamela.com/*",
						"http://www.pamela.com/*",
						"http://pamela.herokuapp.com/*"
					]
				}
			}
		}
	]
}
```

## 2.3. CORS

Dans "Permissions", cliquer sur "Add CORS Configuration" et renseigner avec ("pamela" étant ici le nom de domaine) :

```
<?xml version="1.0" encoding="UTF-8"?>
<CORSConfiguration xmlns="http://s3.amazonaws.com/doc/2006-03-01/">
    <CORSRule>
        <AllowedOrigin>http://pamela.com</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedMethod>DELETE</AllowedMethod>
        <MaxAgeSeconds>3000</MaxAgeSeconds>
        <AllowedHeader>*</AllowedHeader>
    </CORSRule>
    <CORSRule>
        <AllowedOrigin>http://www.pamela.com</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedMethod>DELETE</AllowedMethod>
        <MaxAgeSeconds>3000</MaxAgeSeconds>
        <AllowedHeader>*</AllowedHeader>
    </CORSRule>
    <CORSRule>
        <AllowedOrigin>http://pamela.herokuapp.com</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
        <AllowedMethod>PUT</AllowedMethod>
        <AllowedMethod>POST</AllowedMethod>
        <AllowedMethod>DELETE</AllowedMethod>
        <MaxAgeSeconds>3000</MaxAgeSeconds>
        <AllowedHeader>*</AllowedHeader>
    </CORSRule>
    <CORSRule>
        <AllowedOrigin>*</AllowedOrigin>
        <AllowedMethod>GET</AllowedMethod>
    </CORSRule>
</CORSConfiguration>
```

# 3. Récupérer ses identifiants

1) Dans la barre du haut, cliquer sur votre nom puis sur "Security Credentials"

2) Aller dans le menu "Access Keys (Access Key ID and Secret Access Key)"

3) Récupérer / générer l’access key, ainsi que la secret key qu’il faudra renseigner dans votre `config/application.yml`.

# 4. Télécharger / uploader un bucket entier

On Mac OS (and very similar on Ubuntu or whatever…):

```
$ brew install awscli
```

Configure your repository (see `config/application.yml` if you don't remind your credentials):

```
$ aws configure
```

Then you can download your whole bucket with:

```
$ aws s3 sync s3://mybucket .
```

And the reverse command (to update your s3 bucket):

```
$ aws s3 sync . s3://mybucket
```

With PushUpRails, it will be useful to copy `/uploads` to `/development/uploads`, to have your development environment synced with the production.
