![Screenshot 2025-07-08 124121](https://github.com/user-attachments/assets/963af68b-53ad-4ff0-a122-677bd6ae0470)
![Screenshot 2025-07-08 124148](https://github.com/user-attachments/assets/77889958-a59c-4aba-b5b6-e41cb39ba7a0

**step1:create new repository first**
      dependabot

**step2:add the code in it**
    # requirements.txt

Flask==1.0  # Old and has known vulnerabilities
requests==2.19.1  # Outdated with SSL-related issues
Django==2.2.10  # Vulnerable to XSS and SQL injection

**step3:create another file docker file**
     # Dockerfile

FROM python:3.6  # Deprecated and vulnerable

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["python", "app.py"]

**step4:create next file index.html**
     <!-- index.html -->
<!DOCTYPE html>
<html>
<head>
    <title>Vulnerable Page</title>
    <!-- jQuery version with known vulnerabilities -->
    <script src="https://code.jquery.com/jquery-1.11.1.min.js"></script>
</head>
<body>
    <h1>Hello Vulnerable World!</h1>
    <script>
        $(document).ready(function () {
            alert("This uses outdated jQuery!");
        });
    </script>
</body>
</html>

**step5:go to the settings **
     choose advanced security actions 
      
