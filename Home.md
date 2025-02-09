<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title> ashish - portfolio</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:ital,wght@0,400;1,600&display=swap" rel="stylesheet">
<style>
        *{margin: 0;
            padding: 0; 
        }

        body{
            background-color: rgb(32, 32, 102);
            color: white;
        }
        nav{
            display: flex;
            justify-content: space-around;
            align-items: center;
            height: 80px;
            background-color: rgb(52, 197, 39);
        }
        nav ul{
            display: flex;
            justify-content: center;
            
        }
        nav ul li{
            list-style: none;
            margin: 0 23px;
        }
        nav ul li a{
            text-decoration: none;
            color: white;
        }
        nav ul li a:hover{
            color: rgb(47, 140, 156);
            font-size: 1.01rem;
        }
        main hr{
            border: 1px solid white;
            background-color: rgb(197, 23, 197);
            height: 1px;
            margin: 40px 84px;
        }
        .left{
            font-size: 1.5rem;
        }
        .firstsection{
            display: flex;
            justify-content: space-around;
            align-items: center;
            margin: 23px 0;
        }
        .firstsection > div {
            width: 30%;
        }
        .leftsection{
            font-size:3rem;
            margin: 70px 0;
             
        }
        .rightsection{
            background-color: rgb(32, 32, 102);
        }
        .rightsection img {
            width: 50%;
            margin: 50px 0;
        }
        .red{
            color: red;
        }
        .text-grey{
            color: rgb(160, 35, 35);
        }

        #element{
            color: rgb(53, 172, 92);
        }
        .secondsection{
            max-width: 80vw;
            margin: auto;
        }
        .secondsection h1{
            font-size: 1.9rem;
        } 
        .secondsection .box{
            background-color: rgb(161, 158, 158);
            width: 80vw;
            height: 2px;margin: 56px 0;
            margin: 56px 0;
            
        }
        .vertical{
            height: 93px;
            width: 1px;
            background-color: white;
            margin: 0 100px;
        }

    </style>
</head>
<body>
    <header>
    <nav>
        <div class="left">Ashish's portfolio</div>
        <ul>
            <li><a href="#">home</a></li>
            <li><a href="#">about</a></li>
            <li><a href="#">services</a></li>
            <li><a href="#">project</a></li>
            <li><a href="#">contact me</a></li>
        </ul>
        <div class="right"></div>
        </nav>
    </header>
    <main>
        <section class="firstsection">
            <div class="leftsection">
                Hi ,my name is <span class="red">Ashish</span> 
                <div> I am a web developer</div>
                <span id="element"></span>
            </div>
            <div class="rightsection">
                <img src="developer png.png" alt="">
            </div>

        </section>
        <hr>
        <section class="secondsection">
            <span class="text-grey"> what i have done so far</span>
            <h1>
                work expereince
            </h1>
            <div class="box">
                <div class="vertical"></div>
                <div class="vertical"></div>
                <div class="vertical"></div>
                <div class="vertical"></div>


            </div>


        </section>
    </main>
    <script src="https://unpkg.com/typed.js@2.1.0/dist/typed.umd.js"></script>
    <!-- Setup and start animation! -->
  <script>
    var typed = new Typed('#element', {
      strings: ['<i>web developer</i>', '&amp; web designer', '<i>freelancer</i>'],
      typeSpeed: 50,
    });
  </script>
</body>
</html>
![developer png](https://github.com/user-attachments/assets/2d046007-1889-463a-a30d-2d73ee593de8)

