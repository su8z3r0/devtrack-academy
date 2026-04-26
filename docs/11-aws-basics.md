# Area 11: AWS S3 EC2 RDS

## Obiettivi di Apprendimento

- Configurare storage su S3
- Deploy applicazione su EC2
- Gestire database RDS
- Implementare best practices security

## S3 Storage

### Configurazione

```env
AWS_ACCESS_KEY_ID=your-key
AWS_SECRET_ACCESS_KEY=your-secret
AWS_DEFAULT_REGION=eu-west-1
AWS_BUCKET=devtrack-uploads
```

```php
use Illuminate\Support\Facades\Storage;

// Upload
Storage::disk('s3')->put('avatars/' . $name, $file);

// URL temporaneo
$url = Storage::disk('s3')->temporaryUrl(
    'avatars/' . $name,
    now()->addMinutes(5)
);

// Streaming download
return Storage::disk('s3')->response('documents/' . $name);
```

### Policy Bucket

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::devtrack-uploads/*",
      "Condition": {
        "StringLike": {
          "aws:Referer": ["https://devtrack.example.com/*"]
        }
      }
    }
  ]
}
```

## EC2 Deployment

### Setup Server

```bash
# Update sistema
sudo apt update && sudo apt upgrade -y

# Install PHP, MySQL client, Redis
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y php8.3 php8.3-fpm php8.3-mysql php8.3-redis \
    nginx mysql-client nodejs git

# Install Composer
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

### Deploy Script

```bash
#!/bin/bash
# deploy.sh

cd /var/www/devtrack || exit

git pull origin main
composer install --no-dev --optimize-autoloader
npm ci && npm run build

php artisan migrate --force
php artisan optimize
php artisan view:cache
php artisan config:cache

sudo systemctl reload php8.3-fpm
sudo systemctl reload nginx
```

## RDS Database

### Configurazione Security

- **Public Access**: No (solo da EC2)
- **Security Group**: Ingress solo da EC2 SG
- **Encryption**: Abilitato
- **Backup**: 7 giorni retention
- **Multi-AZ**: Sì (produzione)

```env
DB_CONNECTION=mysql
DB_HOST=devtrack.cluster-xxx.eu-west-1.rds.amazonaws.com
DB_PORT=3306
DB_DATABASE=devtrack
DB_USERNAME=app_user
DB_PASSWORD=secure-password
```

## Esercizi Pratici

1. **S3 Upload**: Upload avatar con presigned URL
2. **S3 Streaming**: Stream video da S3
3. **EC2 Setup**: Configurare server LEMP stack
4. **Auto Deploy**: GitHub Actions → EC2 deploy
5. **RDS Connect**: Connettere Laravel a RDS

---

## Checklist Competenze

- [ ] Configurare bucket S3 con policy corretta
- [ ] Implementare upload diretto a S3
- [ ] Generare presigned URLs
- [ ] Setup EC2 con LEMP stack
- [ ] Configurare RDS con security group
- [ ] Implementare deploy automatico
- [ ] Configurare backup automatici
