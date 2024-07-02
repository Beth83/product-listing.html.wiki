<!DOCTYPE html>
<html lang="en>"
<head>
    <meta charset="UTF-8">
    <meta nane="viewpoint"
    Content="width=device-width, initial scale=1.0">
    <title>Online Store-Product listing</title>
    <style>
        body {
            font-family: Arial sans-serif;
            margin:0
            padding: 20px;
            background color#f4f4f4
        }
        h1{
            text: align centercolor #333;
        }
        table{
            width: 100%;
            border-collapse: collapse;
            margin:20px 0;
            background-color: #fff;
        }
        th, td{
            padding; 15px;
            text-align:left;
            border: 1px solid #ddd
        }
        th{
            background-color: #f2f2f2;
        }
        tr:nth-child(even){
            background: color: #f9f9f9;
        }
        tr:hover{
            background-color:#f1f1f1;
        }
        img{width:100px;
        height:auto;
        }
        .purchase-link{
            text-decoration: :none;
            color:white;
            background_color: #4caf50;
            padding: 10px 20px;
            border radius: 5px;
        }
        .purchase-link hover{
            background-color: #45a049;
        }
    </style>
</head>
<body>
    <h1> Product Listing</h1>
    <table>
        <thead>
            <tr>
                <th> Image</th>
                <th> Product name</th>
                <th> Description</th>
                <th>Price</th>
                <th> Buy Now</th>
            </tr>
        </thead>
        <tbody> 
            <tr>
                <td><img src="https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.desertcart.co.ke%2Fproducts%2F67882076-nivea-sun-uv-sunscreen-face-shine-control-cream-for-mat-look-spf-50-50-ml&psig=AOvVaw30YV338H4UQzJzRbjCFOme&ust=1719979022735000&source=
                    images&cd=vfe&opi=89978449&ved=0CBEQjRxqFwo
                    TCNDjyqy7h4cDFQAAAAAdAAAAABAE"alt="Product 1"></td>
                <td> Nivea sunscreen</td>
                <td> Nivea sunscreen protects you 
                    against uva rays and premature aging preventing moisture loss </td>
                <td> Ksh.3000</td>
                 <td><a href="buy-product1.html"
                    class="purchase-link"> Buy Now</a></td>
                                
            </tr>
            <tr>
                <td> <img src= "https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.nivea.co.ke%2Fproducts%2Fperfect-and-radiant-3-in-1-cleanser-150ml-60010510011180056.html&psig=AOvVaw3-zncWWATDJdY_FKGrTiDo&ust=1719980131468000&source=
                    images&cd=vfe&opi=
                    89978449&ved=0CBEQjRxqFwoTCNiNgri_h4cDFQAAAAAdAAAAABAE"alt="Product 2"></td>
                    <td> Nivea cleanser</td>
                    <td> Nivea cleanser removes impurities and make up to help prevent break outs which causes blemishes. </td>
                    <td> Ksh.1200</td>
                    <td><a href="buy-product2.html"
                        class="purchase-link"> Buy Now</a></td>
            </tr>
        </tbody>
    </table>
</body>