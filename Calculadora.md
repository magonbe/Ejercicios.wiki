```html
<!doctype html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>calculadora</title>
	<style>
		table{
			background-color:#9ED2EA;
			width:350px;
			border:1px solid black;
			margin left:auto;
			margin right: auto;
			-webkit-box-shadow: 10px 10px 5px 0px rgba(84,139,143,1);
-moz-box-shadow: 10px 10px 5px 0px rgba(84,139,143,1);
box-shadow: 10px 10px 5px 0px rgba(84,139,143,1);
		
		}
	
		.on{
			border:1px solid black;
		
			padding: 20px ;
			background-color: #FFA0A9;
			border-radius: 10px 10px 10px 10px;
				border-radius: 10px 10px 10px 10px;
				-moz-border-radius: 10px 10px 10px 10px;
				-webkit-border-radius: 10px 10px 10px 10px;
				border: 1px solid #3d383d;
				border-spacing: 30px;
				-webkit-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
-moz-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
			}
		
		.pantalla{
			border:1px solid black ;
			margin: auto;
			background-color:#7FA8BC;
			padding: 20px 80px;
				border-radius: 10px 10px 10px 10px;
				border-radius: 10px 10px 10px 10px;
				-moz-border-radius: 10px 10px 10px 10px;
				-webkit-border-radius: 10px 10px 10px 10px;
				border: 1px solid #3d383d;
				-webkit-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
-moz-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
			
		}
		.numero{
			border:1px solid 3d383d;
			border-radius: 10px 10px 10px 10px;
				border-radius: 10px 10px 10px 10px;
-moz-border-radius: 10px 10px 10px 10px;
-webkit-border-radius: 10px 10px 10px 10px;
border: 1px solid #000000;
			padding: 20px 20px;
			background-color: #FFFFFF;
			border-spacing: 40px;
			border-spacing: 30px;
			-webkit-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
-moz-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
		}
		
		.punto{
			border:1px solid 3d383d;
			border-radius: 10px 10px 10px 10px;
				border-radius: 10px 10px 10px 10px;
				-moz-border-radius: 10px 10px 10px 10px;
				-webkit-border-radius: 10px 10px 10px 10px;
				border: 1px solid #3d383d;
			background-color: #ffffcc;
			padding: 20px 20px;
			border-spacing: 30px;
			-webkit-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
-moz-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
		
		}
		.igual{
			border:1px solid 3d383d;
			border-radius: 10px 10px 10px 10px;
				border-radius: 10px 10px 10px 10px;
				-moz-border-radius: 10px 10px 10px 10px;
				-webkit-border-radius: 10px 10px 10px 10px;
				border: 1px solid #3d383d;
			background-color: #F1FE92;
			padding: 20px 20px;
			border-spacing: 30px;
			-webkit-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
-moz-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
		}
		
		.operaciones{
			border:1px solid 3d383d;
			border-radius: 10px 10px 10px 10px;
				border-radius: 10px 10px 10px 10px;
				-moz-border-radius: 10px 10px 10px 10px;
				-webkit-border-radius: 10px 10px 10px 10px;
				border: 1px solid #3d383d;
			padding: 20px 20px;
			background-color: #FEDABA;
			border-spacing: 30px;
			-webkit-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
-moz-box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
box-shadow: 10px 10px 5px 0px rgba(94,87,94,1);
		}
			.td{
			-webkit-box-shadow: inset 10px 10px 5px 0px rgba(194,46,194,1);
-moz-box-shadow: inset 10px 10px 5px 0px rgba(194,46,194,1);
box-shadow: inset 10px 10px 5px 0px rgba(194,46,194,1);
		
				
			}
		
		
	</style>
	
</head>
<body>
<!--Container:Inicio-->
	<container>
	<!--Tabla:inicio-->
		<table>
		<tr>
			<td class="on">C</td>
			<td colspan="3" class="pantalla"><p>PANTALLA</p></td>
		</tr>
		<tr>
			<td class="numero">7</td>
			<td class="numero">8</td>
			<td class="numero">9</td>
			<td class="operaciones">+</td>
		</tr>
		<tr>
			<td class="numero">4</td>
			<td class="numero">5</td>
			<td class="numero">6</td>
			<td class="operaciones">-</td>
		</tr>
		<tr>
			<td class="numero">1</td>
			<td class="numero">2</td>
			<td class="numero">3</td>
			<td class="operaciones">/</td>
		</tr>
		<tr>
			<td class="numero">0</td>
			<td class="punto">.</td>
			<td class="igual">=</td>
			<td class="operaciones">*</td>
		</tr>
		
	</table>
		<!--Tabla:fin-->
	</container>
<!--Container:fin-->
	
</body>
</html>
```
![](http://grabilla.com/05b19-1fc99c27-f1a2-478d-8726-bf91df491cc7.png)
