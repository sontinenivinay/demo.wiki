ICP3

Created a HTML page which includes some bootstrap code in that index.html

<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css"
          integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
    <script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"
            integrity="sha384-JjSmVgyd0p3pXB1rRibZUAYoIIy6OrQ6VrjIEaFf/nJGzIxFDsf4x0xIM+B07jRM" crossorigin="anonymous">

This above mentioned code is used to link the bootstrap with the HTML.

After that i have created the containers in that added rows and columns in that to achieve the required goals as per the ICP.

Source Code :
<div class="container">
    <div class="row" style="padding: 4px;height:auto">
        <div class="col-lg-2">
            <img alt="PlaceHolderImage1" src="PlaceHolderImages//bean.jpg">
        </div>
        <div class="col-lg-10">
            <h1 class="text-right" style="font: jis78">VINAY SONTINENI</h1>
            <h3 class="text-right">Student</h3>
        </div>
    </div>
</div>
<hr style="border-top: 5px solid rgba(0, 0, 0, 0.1);margin-right: auto;
   margin-left: auto;"/>
<!--this is the container with one large image and with three small images -->
<div class="container">
    <div class="row" style="padding: 4px">
        <div class="col-md-12">
            <img class="img-fluid" alt="PlaceHolderImage2" src="PlaceHolderImages/image.png" style="width: 100%;height: 300px">
        </div>
    </div>
    <div class="row" style="padding: 4px">
        <div class="col-lg-12">
            <h2>Featured Work </h2>
        </div>
    </div>
    <div class="row" style="height: 200px">
        <div class="col-lg-4">
            <img class="img-responsive" alt="PlaceHolderImage3" src="PlaceHolderImages/app2.png" style="width: 100%;">
        </div>
        <div class="col-lg-4">
            <img class="img-responsive"  alt="PlaceHolderImage3" src="PlaceHolderImages/app3.png" style="width: 100%">
        </div>
        <div class="col-lg-4">
            <img class="img-responsive" alt="PlaceHolderImage3" src="PlaceHolderImages/app1.png" style="width: 100%">
        </div>
        <div class="col-lg-4">
            <h2 class="text-center">Flower </h2>
        </div>
        <div class="col-lg-4">
            <h2 class="text-center">Sun </h2>
        </div>
        <div class="col-lg-4">
            <h2 class="text-center">Application </h2>
        </div>
    </div>
</div>


</body>
</html> 

Output:



