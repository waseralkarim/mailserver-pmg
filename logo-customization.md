# How to Change Logo in Roundcube (iRedMail)

**Default Roundcube Path in iRedMail**:

```bash
/opt/www/roundcubemail/skins/elastic/images/
```

### To change the login page logo:

1. **Go to the logo folder**:
    
    ```bash
    cd /opt/www/roundcubemail/skins/elastic/images/
    ```
    
2. **Backup original in case if you want to restore old ones**:
    
    ```bash
    cp logo.svg logo.svg.bak
    cp favicon.ico favicon.ico
    ```
    
3. **Replace it**:
    - Copy your custom logo file (preferably SVG or PNG converted to SVG).
    - Name it `logo.svg` and place it in the same folder:
        
        ```bash
        cp /path/to/your_logo.svg /opt/www/roundcubemail/skins/elastic/images/logo.svg
        ```
        
4. **Restart services**:
    
    ```bash
    systemctl restart php8.3-fpm
    systemctl restart nginx
    ```
    
    > Replace php8.3-fpm with your PHP version (php7.4-fpm etc.)
    > 
5. **Clear browser cache**, then reload the login page.
