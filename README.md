# shamshod07<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="stylesheet" href="./style.css" />
    <title>Trafalgar</title>
  </head>
  <body>
    <header class="header">
      <div class="container">
        <nav class="nav__bar">
          <a href="" class="logo">
            <img src="./images/logo.png" alt="" />
          </a>

          <ul class="list">
            <li><a href="#!" class="list__link">Home</a></li>
            <li><a href="#!" class="list__link">Find a doctor</a></li>
            <li><a href="#!" class="list__link">Apps</a></li>
            <li><a href="#!" class="list__link">Testimonials</a></li>
            <li><a href="#!" class="list__link">About us</a></li>
          </ul>
        </nav>

        <div class="header__info">
          <div class="header__left">
            <h1 class="title">Virtual healthcare for you</h1>
            <p class="text">
              Trafalgar provides progressive, and affordable healthcare,
              accessible on mobile and online for everyone
            </p>
            <a href="" class="header__btn"> Consult today </a>
          </div>
          <img src="./images/header__img.png" alt="" />
        </div>
      </div>
    </header>
    



  </body>
</html>
@import url('https://fonts.googleapis.com/css2?family=Mulish:ital,wght@0,200..1000;1,200..1000&display=swap');

*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    list-style: none;
    text-decoration: none;
    font-family: 'Mulish', sans-serif;
}


.container{
    max-width: 1200px;
    width: 100%;
    margin: 0 auto;
    padding: 0 20px;
}

.nav__bar{
    padding: 20px 0;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.list{
    display: flex;
    align-items: center;
    gap: 30px;
}

.list__link{
    color: gray;
    transition: .5s;
}

.list__link:hover{
    color: black;
}

.header__info{
    margin-top: 50px;
    display: flex;
    align-items: center;
    width: 100%;
    justify-content: space-between;
    gap: 20px;
}

.header__info img{
    width: 600px;
}

.header__left{
    max-width: 450px;
    width: 100%;
    display: flex;
    flex-direction: column;
    gap: 35px;
}

.title{
    font-size: 45px;
    line-height: 56px;
}

.text{
    font-size: 19px;
    line-height: 35px;
    color: gray;
}

.header__btn{
    width: 200px;
    height: 50px;
    border: 2px solid #458FF6;
    border-radius: 55px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: #458FF6;
}

.header__btn:hover{
    background-color: #458FF6;
    color: white;
    transition: .5s;
}
