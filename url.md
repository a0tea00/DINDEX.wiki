<!DOCTYPE html>
<html><head>

</head>
<body>
<div id="link"></div>
<input id="pattern">

</input>
<br></br>
<input id="startDate">

</input>

<script>
var p = document.getElementById("pattern");
var s = document.getElementById("startDate");
var l = document.getElementById("link");

var pattern = [1,0,1,0,1,0,0];
var startDate = new Date(2015, 11, 1);


var m1   = (function(p, s){
	var pstr ="";
	var sstr = s.getTime().toString(16);
	
	for (var i in p){
		pstr += p[i];
	}
	
	pstr = (parseInt(pstr, 2)).toString(16);
	
	str = pstr + "-" + sstr;
	return str; 
}(pattern, startDate ));



l.innerHTML = window.location.toString().split('?')[0] + "?" + m1;

var url = window.location.toString().split('?');

m2 = url[1].split("-");

pArray = (parseInt(m2[0], 16).toString(2)).split("");

p.value = pArray.toString();
var d = new Date(parseInt(m2[1], 16));
s.value = d
</script>

</body></html>