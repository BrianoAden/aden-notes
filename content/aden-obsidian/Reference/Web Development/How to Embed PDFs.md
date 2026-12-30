---
type: how-to
---
2025-08-25 17:20

Status:

Tags: Web Development

To embed pdfs, you will need to use the *iframe* tag. It should look something like

	<body>
		<iframe src = "/path" frameborder="0"></iframe>
	</body>

frameborder = "0" removes border native to iframe. src is the path to the pdf file. 
  
# References
