DIndex  = {};

DIndex.START_DATE = new Date(2015, 8, 18);
DIndex.START_INDEX = 1;
DIndex.INDEX_RANGE = 4;
DIndex.GAP_LENGTH = 2;
DIndex.STACK_LENGTH = 3;
DIndex.WEEK_ROW_SHOWN = 4;
DIndex.WEEK_ROW_CURRENT = 0; //start from 0
DIndex.WEEKDAYS = 7; //7 day starts from 1, sunday is 0


DIndex.Meta = {};
DIndex.WeekRows = [];

DIndex.InitMeta= function (){
	this.Meta.IndexRow = [];
	this.Meta.SpanLength  = (this.GAP_LENGTH+ this.STACK_LENGTH); 
	this.Meta.TotalLength = this.Meta.SpanLength* this.INDEX_RANGE;
	
	this.Meta.CurrentDate = new Date();
	
	var label = 1;
	
	for(var i = 0 ; i < this.Meta.TotalLength; i++){
		if ( i % this.Meta.SpanLength < this.STACK_LENGTH){
			
				if (label%this.INDEX_RANGE == 0){
					this.Meta.IndexRow[i] =  (label%this.INDEX_RANGE + this.INDEX_RANGE);
				}else{
					this.Meta.IndexRow[i] =  (label%this.INDEX_RANGE);
				}
				label++;
			
		}else{
			this.Meta.IndexRow[i] = -1;
		}
	}
	
	var dayOffSet = this._DayDiff(this.START_DATE, this.Meta.CurrentDate);
	
	for (var i = 0; i < this.Meta.IndexRow.length; i++){
		if (this.Meta.IndexRow[i] == this.START_INDEX){
			this.Meta.TodayPointer = i;
		}
	}
	//this.Meta.TodayPointer = this.START_INDEX * this.Meta.SpanLength - this.GAP_LENGTH - 1;
	this.Meta.TodayPointer += dayOffSet;
	this.Meta.FirstPointer = this.Meta.TodayPointer - this.Meta.CurrentDate.getDay() - this.WEEKDAYS*this.WEEK_ROW_CURRENT; //start from Sunday index(0)
	this.Meta.CurrentPointer = this.Meta.FirstPointer;
	
}

DIndex.NextWeek = function(){
	
	var weekRow = []; 
	for (var i =  0 ; i < this.WEEKDAYS; i++){
		var unsign = (i+this.Meta.CurrentPointer)%this.Meta.TotalLength;
		
		/* negative index is not a requirement for now
		if (unsign < 0){
			unsign = this.Meta.TotalLength + unsign;
		}
		*/
		weekRow[i] = this.Meta.IndexRow[unsign];
	}

	this.Meta.CurrentPointer += this.WEEKDAYS;
	return weekRow;
}
DIndex._DayDiff = function(a, b){
        var _MS_PER_DAY = 1000 * 60 * 60 * 24;
		var utc1 = Date.UTC(a.getFullYear(), a.getMonth(), a.getDate());
		console.log(b);
		var utc2 = Date.UTC(b.getFullYear(), b.getMonth(), b.getDate());

		return Math.floor((utc2 - utc1) / _MS_PER_DAY);
}

DIndex.PrePopulate = function(){
	
	for(var i = 0; i < this.WEEK_ROW_SHOWN; i++ ){
		this.WeekRows[i] = this.NextWeek();
	}
}
