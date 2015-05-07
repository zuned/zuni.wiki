<pre>
`	$(document).on('click keyup','a, button' ,function(e){`
		`console.log($(e.target).parents().hasClass('headerBorder'))`
		`if($(e.target).parents().hasClass('headerBorder')){`
			`//alert('Cant Go')`
			`console.log($(this).attr('href'))`
			`return false;`
		`}`
		
	`});`

</pre>
This Code will stop all keyup and click event which occurred on button or anchor button whose parent object has class headerBorder