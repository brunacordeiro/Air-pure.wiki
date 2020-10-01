A qualidade do ar de um ambiente está diretamente relacionada ao conforto térmico dos ocupantes que, por sua vez, é determinado pelos sistemas de climatização. Nos ambientes climatizados a Temperatura Ambiente e Umidade Relativa do Ar interferem na qualidade do ar, principalmente durante a estiagem de chuvas em que o ar se encontra parcialmente seco, além disso a umidade auxilia no combate aos fungos que podem se desenvolver nos ambientes climatizados.

`<!DOCTYPE html>
<html lang="en">
<head>
<title>JavaScript - read JSON from URL</title>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.1/jquery.min.js"></script>
 <script>
   	   
 $(function() {
   setTime();
   function setTime() {
		var date = new Date().getTime();
		  //var string = "Timestamp: "+date;
		
		//Adicionar cdg para atualizar
		fetch('https://api.thingspeak.com/channels/1153475/feeds/last.json?api_key=G75ZY80ZLPN9OXEQ')
		.then(response => response.json())
		.then(data => {
		
		//temperatura
		if (data.field1 < 27) {
		document.getElementById("temperatura").style.color = '#08298A';
		document.getElementById("temperatura").innerHTML = data.field1 +" °C";
		
		}
		if (data.field1 >= 27) {
		document.getElementById("temperatura").style.color = 'red';
		document.getElementById("temperatura").innerHTML = data.field1 +" °C";
		}
		})
		.catch(error => console.error(error))
		
			
		//fim cdg atualizar

		setTimeout(setTime, 3000);
		  $('#setTime').html(string);
        }
	});
	
</script>

<body>
	<div class="div-float">
		<h1 id="temperatura" style="text-align:center"></h1>
		<p  class="div-texto" style="text-align:center">Temperatura</p>	
		<p style="text-align:center">Faixa Recomendável: 20°C à 26°C</p>

	</div>

</body>

<style rel="stylesheet" type="text/css">



.div-texto{
	  font-size:20px;
	  color: #08298A;
}

.div-clear {
	clear: center;
}
</style>
</html>`