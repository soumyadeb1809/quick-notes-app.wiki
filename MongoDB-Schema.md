
User
{
_id: ObjectID('123jhbqwd'),
Name:'Parul Sinha',
Email:'Parul@dell.com',
profileURL:'/parul',
Preference:[
	uiMode:'L',
	Selection:[
		Notebook:'',
		Section:'',
		Note:''
		]
	]
accessToken:'HGF&*E89',
Notebooks:
	[
	ObjectID('CCC1')
	]
}



Notebook- 
{
_id:ObjectID('CCC1'),
notebookName: 'Geometry',
Sections:
	[
	{
	sectionName: 'Geometry',
	Notes:
		[
		ObjectID('AAA1'),
		ObjectID('AAA2'),
		ObjectID('AAA3')
		]
	},
	{
	sectionName: 'Geometry2',
	Notes:
		[
		ObjectID('AAA1'),
		ObjectID('AAA2'),
		ObjectID('AAA3')
		]
	},
	{
	sectionName: 'Geometry3',
	Notes:
		[
		ObjectID('AAA1'),
		ObjectID('AAA2'),
		ObjectID('AAA3')
		]
	}
	]
}

Note- 
{
_id:ObjectId('AAA1'),
pageName: 'Circles',
pageContent:'ssssssssssssssssssssssssss',
updatedDate:'',
CreatedDate:''
}


