# Simplifying repeated template calls
Before:  
`"states": [  
	{  
		"template": "pulse",  
		"time": "start:57"  
	},  
	{  
		"template": "pulse",  
		"time": "start:123"  
	},  
	{  
		"template": "pulse",  
		"time": "start:153"  
	}  
]`  
After:  
 ```json
"states": [
	{
		"template": "pulse",
		"time": ["start:57", "start:123", "start:153"]
	}
]
```