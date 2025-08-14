### Project Structure
1. **index.html** - Main HTML file.
2. **styles.css** - Custom styles (if needed).
3. **images/** - Folder for images used in the carousel and other sections.

### index.html
```html
<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="มจพ. คือ มหาวิทยาลัยแห่งการสร้างสรรค์ประดิษฐกรรมสู่นวัตกรรม">
    <title>King Mongkut's University of Technology North Bangkok</title>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css">
    <link rel="stylesheet" href="styles.css">
</head>
<body>

    <!-- Navbar -->
    <nav class="navbar navbar-default">
        <div class="container">
            <div class="navbar-header">
                <a class="navbar-brand" href="#">KMUTNB</a>
            </div>
            <ul class="nav navbar-nav">
                <li class="active"><a href="#">หน้าแรก</a></li>
                <li><a href="#">เกี่ยวกับเรา</a></li>
                <li><a href="#">ข่าวสาร</a></li>
                <li><a href="#">ติดต่อเรา</a></li>
            </ul>
        </div>
    </nav>

    <!-- Carousel -->
    <div id="banner-carousel" class="carousel slide" data-ride="carousel">
        <div class="carousel-inner">
            <div class="item active">
                <img src="images/banner1.jpg" alt="Banner 1" class="img-responsive">
            </div>
            <div class="item">
                <img src="images/banner2.jpg" alt="Banner 2" class="img-responsive">
            </div>
            <div class="item">
                <img src="images/banner3.jpg" alt="Banner 3" class="img-responsive">
            </div>
        </div>
        <a class="left carousel-control" href="#banner-carousel" data-slide="prev">
            <span class="glyphicon glyphicon-chevron-left"></span>
        </a>
        <a class="right carousel-control" href="#banner-carousel" data-slide="next">
            <span class="glyphicon glyphicon-chevron-right"></span>
        </a>
    </div>

    <!-- Main Content -->
    <div class="container">
        <h1>ยินดีต้อนรับสู่ มจพ.</h1>
        <p>มหาวิทยาลัยแห่งการสร้างสรรค์ประดิษฐกรรมสู่นวัตกรรม</p>
        <div class="row">
            <div class="col-md-4">
                <h2>ข่าวสาร</h2>
                <p>รายละเอียดข่าวสารต่างๆ</p>
            </div>
            <div class="col-md-4">
                <h2>กิจกรรม</h2>
                <p>รายละเอียดกิจกรรมต่างๆ</p>
            </div>
            <div class="col-md-4">
                <h2>บริการ</h2>
                <p>รายละเอียดบริการต่างๆ</p>
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <p class="text-muted">© 2023 King Mongkut's University of Technology North Bangkok</p>
        </div>
    </footer>

    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.12.4/jquery.min.js"></script>
    <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js"></script>
</body>
</html>
```

### styles.css
```css
body {
    padding-top: 50px;
}

.carousel-inner > .item > img {
    width: 100%;
    height: auto;
}

.footer {
    background-color: #f8f8f8;
    padding: 20px 0;
    text-align: center;
}
```

### Images
You will need to create an `images` folder in your project directory and add the images you want to use for the carousel (e.g., `banner1.jpg`, `banner2.jpg`, `banner3.jpg`).

### Instructions
1. Create a new folder for your project.
2. Inside the folder, create the `index.html` and `styles.css` files.
3. Create an `images` folder and add your banner images.
4. Open `index.html` in a web browser to view your replicated KMUTNB website.

This is a basic structure and can be expanded with more features and styles as needed. You can also customize the content and styles to better match the original website.