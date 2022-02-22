Instead of typing the data in a local variable in a `.js` file (like we did in the previous lab), we can load data asynchronously from external files. The D3 built-in methods make it easy to load JSON, CSV and other data file types. The use of the right file format depends on the data - JSON should be used for hierarchical data and CSV is usually a proper way to store tabular data.

By calling D3 methods like `d3.csv()`, `d3.json()`, `d3.tsv()` etc. we can load external data resources in the browser:

	d3.csv('baseball_hr_leaders_2017.csv').then(function(dataset) {
		// the variable `dataset` is an array of data elements
	});

The above function takes two arguments: a string representing the path of the file, and an anonymous function. Usually, we call the anonymous function a **callback function**.

You may wonder how the callback function works. In our data loading problem, loading a file from the disk or an external server takes a while. The callback function is executed only until receiving a notification that the data loading process is complete.

The implication is that **code that depends on the dataset should exist only in the callback function**. This makes sure that your data-dependent code will have access to the data. To clarify this, let's look at the following example:

	d3.csv('baseball_hr_leaders_2017.csv').then(function(dataset) {
		console.log("Line 1: inside the callback function");
	});
	console.log("Line 2: outside the callback function");

In this example, `console.log("Line 2: outside the callback function");` is executed first. The CSV file is then loaded into the browser. Finally, `console.log("Line 1: inside the callback function");` is executed. Hence, if you put your data-dependent code outside the callback function, it might be executed before your data file is loaded and may not have access to the data.

> A NOTE ON FILE NAMING CONVENTION: Always use something like `d3.csv("baseball_hr_leaders_2017.csv")` (without `./`) and not `d3.csv("./baseball_hr_leaders_2017.csv")` (with `./`). The latter works in Mac on a local server but not on Windows, while the first one works in both Mac and Windows.
