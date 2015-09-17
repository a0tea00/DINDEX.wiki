<!DOCTYPE html>

<html>
<head>
<script src="dindex.js"></script>
<link rel="stylesheet" type="text/css" href="normal.css">
<link rel="stylesheet" type="text/css" href="dindex.css">
</head>
<body>
<div id="dindex" class="stage">
	<div class = "panel-bar">
		<h1>My Plan <small>DIndex v0.1</small></h1>
	</div>
	<div class = "panel-bar">
		<div class="day-cell"><h1>Sun</h1></div>
		<div class="day-cell"><h1>Mon</h1></div>
		<div class="day-cell"><h1>Tue</h1></div>
		<div class="day-cell"><h1>Wed</h1></div>
		<div class="day-cell"><h1>Thu</h1></div>
		<div class="day-cell"><h1>Fri</h1></div>
		<div class="day-cell"><h1>Sat</h1></div>
	</div>
	
</div>
<div id="dindex" class="stage">
	<div id= "OMW" class = "panel-bar btn">
		<h1>+</h1>
	</div>
</div>
<script>
	DIndex.InitMeta();
	DIndex.PrePopulate();

	var weekCount =0;	
	var dayCount = DIndex.Meta.FirstPointer;
	
	function showWeek(){
		var panelBar = document.createElement("div");
		panelBar.setAttribute("class", "panel-bar");
		panelBar.id = "w_" +  weekCount;
		
		for (var i =0; i < DIndex.WEEKDAYS; i++){
			var dayCell = document.createElement("div");
			dayCell.setAttribute("class", "day-cell");
			
			dayCell.id= "d_" + (i+ dayCount);
			
			if (DIndex.WeekRows[weekCount][i] > 0){
			
				dayCell.innerHTML = "<h1>"+DIndex.WeekRows[weekCount][i] +"</h1>";
				
			}else{
				dayCell.innerHTML = "Rest";
			}
			
			panelBar.appendChild(dayCell);
		}
		
		dayCount+= DIndex.WEEKDAYS;
		document.getElementById("dindex").appendChild(panelBar);
		
	}
	
	
	function oneMoreWeek(){
		DIndex.WeekRows[weekCount] = DIndex.NextWeek();	
		console.log(weekCount);
		showWeek();
		weekCount ++;
	}
	
	//start
	
	for(; weekCount < DIndex.WeekRows.length; weekCount ++){
		showWeek(weekCount, dayCount);
		
	}
	
	var todayCellId = "d_" + DIndex.Meta.TodayPointer;
	document.getElementById(todayCellId).setAttribute("class", "day-cell today-cell");
	
	document.getElementById("OMW").addEventListener("click",oneMoreWeek );
	
</script>
</body>
</html>