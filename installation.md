# Web Server Installation Guide

This guide outlines the steps to deploy the Mc simple website application on various web server environments. Follow the instructions carefully to ensure a successful setup.

---

## Web Server Installation (Apache, Nginx, etc.)

1. **Download the Build**:
   - Obtain the **latest build** of the Mc simple website application from GitHub.

2. **Extract Files**:
   - Extract the content of the `www/browser` folder into the `www` or `html` directory of your web hosting service.

3. **Edit Configuration File**:
   - Navigate to `assets/config` and modify the `config.ts` file to fit your requirements.

4. **Enable Modules**:
   - Configure and activate the modules  you wish to use in the application they all have their config file stored under `assets/config/modules`.

5. **Reload**:
   - Refresh your browser to see the applied changes.

---

## Apache Configuration

1. **Enable Apache Modules**:
   - Run the following commands to enable necessary modules:
     ```bash
     a2enmod rewrite
     a2enmod headers
     ```

2. **Configure Virtual Host**:
   - Create or edit your Apache configuration file (e.g., `/etc/apache2/sites-available/msw.conf`):
     ```apache
     <VirtualHost *:80>
         ServerName your-domain.com

         DocumentRoot /path/to/your/app

         <Directory /path/to/your/app>
             Options Indexes FollowSymLinks
             AllowOverride All
             Require all granted
         </Directory>

         ErrorLog ${APACHE_LOG_DIR}/error.log
         CustomLog ${APACHE_LOG_DIR}/access.log combined
     </VirtualHost>
     ```

3. **Restart Apache**:
   - Restart the Apache service to apply changes:
     ```bash
     systemctl restart apache2
     ```

---

## Nginx Configuration

1. **Create Nginx Server Block**:
   - Edit your Nginx configuration file (e.g., `/etc/nginx/sites-available/msw):
     ```nginx
     server {
         listen 80;
         server_name your-domain.com;

         root /path/to/your/app;
         index index.html;

         location / {
             try_files $uri /index.html;
         }
     }
     ```

2. **Link the Configuration**:
   - Enable the configuration by linking it:
     ```bash
     ln -s /etc/nginx/sites-available/msw /etc/nginx/sites-enabled/
     ```

3. **Restart Nginx**:
   - Restart the Nginx service:
     ```bash
     systemctl restart nginx
     ```

Ensure your `index.html` and other static files are placed in the specified directory.

---

## Docker Installation (Coming Soon)

Currently, Docker support is under development. In the meantime, you can:

1. **Customize Locally**:
   - Edit the configuration file on your local machine.

2. **Build Docker Image**:
   - Build a custom Docker image using the modified files.

3. **Deploy**:
   - Deploy the Docker container on your server.