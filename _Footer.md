#隊員 Member
|欄位	|說明	|DB Colume Name	DB Colume Type	備註
|姓名	|	name	text	
|UID	|對應報名系統	uid	int	PRIMARY INDEX
|現金	|	money	int	
|生存狀態|		status	int	0:死, 1:活
|分數	|	score	int	
|求救狀態|		help_status	int	0:沒事, 1:求救中
|GPS 經度|	東向為正，西半球為負	position_e	double	
|GPS 緯度|	北向為正，南半球為負數	position_n	double	