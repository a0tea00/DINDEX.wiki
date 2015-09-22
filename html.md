<!DOCTYPE html>
<html><head><meta http-equiv="Content-Type" content="text/html; charset=windows-1252">
<script src="./workout_files/dindex.js"></script>
<link rel="stylesheet" type="text/css" href="./workout_files/normal.css">
<link rel="stylesheet" type="text/css" href="./workout_files/dindex.css">
<link rel="stylesheet" type="text/css" href="./workout_files/dindex_theme.css">
</head>
<body>
<div id="dindex" class="stage">
	<div class="panel-bar">
		<h1>Workout Schedule <small id="version">Dindex v0.1.2</small></h1>
	</div>
	<div class="panel-bar">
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
	<div id="OMW" class="panel-bar btn">
		<h1>+</h1>
	</div>
    <div class="panel-bar">
            <p>© 2015 Trey Huang. Workout Plan Page (v1.4), powered by DIndex.</p>
	</div>
</div>

<script>
    document.getElementById("version").innerHTML = "Dindex v"+DIndex.VERSION;
    
	DIndex.InitMeta();
	DIndex.PrePopulate();

	var weekCount =0;	
	var dayCount = DIndex.Meta.FirstPointer ;
	
	function showWeek(){
		var panelBar = document.createElement("div");
		panelBar.setAttribute("class", "panel-bar");
		panelBar.id = "w_" +  weekCount;
		
		for (var i =0; i < DIndex.WEEKDAYS; i++){
			var dayCell = document.createElement("div");
			dayCell.setAttribute("class", "day-cell");
			
			dayCell.id= "d_" + (dayCount++);
			
			var dayLabel = "Day "+ dayCount + ". ";
			
			if (DIndex.WeekRows[weekCount][i] > 0){
				
				if( dayCount == (DIndex.Meta.TodayPointer+1)){
					dayCell.innerHTML = dayLabel + "<h3>Workout #"+(DIndex.RankOfToday()+1)+"<h3></h> <h1>Rotine "+DIndex.WeekRows[weekCount][i] +"</h1>";
				}else{
					dayCell.innerHTML = dayLabel + "Workout! <h1>"+DIndex.WeekRows[weekCount][i] +"</h1>";
				}
					
				
				
			}else{
				dayCell.innerHTML =dayLabel + " Rest... ";
			}
			
			panelBar.appendChild(dayCell);
			
		}
		
		//dayCount+= DIndex.WEEKDAYS;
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
    var today = document.createElement("h3");
	
    today.innerHTML =DIndex.Meta.CurrentDate.toLocaleDateString();
	document.getElementById(todayCellId).setAttribute("class", "day-cell today-cell");
	
    document.getElementById(todayCellId).appendChild(today);
	
	document.getElementById("OMW").addEventListener("click",oneMoreWeek );
	
</script>

</body></html>