## To use filter 
	select the first cell of a sheet then click - ctrl + shift + L 
	or use from Data > Filter.

## To Remove filter 
	mouse right click then clear filter or deselect from Data Menu.

## For removing Blank rows
	 filter> check blank from at last. then delete using ctrl- 
## Best font for excel is -
	 Segoe UI or Verdana , Calibri , Consolas

### Create Dropdown
	For creating dropdown - create a list> 
	select the cell want to where create dropdown.
	go to Data Menu> Data Validation>Choose List from dropdown>
	Select the list cells  

### Create Seiral Numbers
	for creating serial number use this formula and Drag down to end cell
		=IF(E9="","",COUNTIF($E$9:E9,"<>")) or 
		=IF(E20="","",COUNTA($E$20:E20))
	here E9 or E20 is the cell number of next column of 
	serial number. Serial Number will skip if the row is empty

### #VALUE! Error Fixing 
	কোনো ফর্মুলায় হঠাৎ #VALUE! আসলে তা সুন্দরভাবে লুকিয়ে রাখতে বা বিকল্প মান দেখাতে IFERROR করে ঠিক করা যায়। 
	=IFERROR(ফর্মুলা, 0) (এর অর্থ: মূল ফর্মুলায় ভুল/VALUE এরর আসলে এক্সেল সেখানে #VALUE! না দেখিয়ে ০ দেখাবে।)

### Excel Vlookup
	Formula - =VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])

	১. lookup_value (যা খুঁজছেন): যে তথ্যের ওপর ভিত্তি করে ডাটা খুঁজতে চান (যেমন: Roll Number বা Product ID)।

	২. table_array (যে টেবিলে খুঁজবেন): পুরো ডাটা টেবিলের রেঞ্জ (যেখান থেকে ডাটা খুঁজে বের করতে হবে)।

	৩. col_index_num (কত নম্বর কলামের ডাটা চান): আপনার কাঙ্ক্ষিত তথ্যটি টেবিলের কত নম্বর কলামে আছে? (১, ২, ৩... ইত্যাদি)।

	৪. range_lookup (শর্ত): একদম নিখুঁত ম্যাচ চাইলে 0 বা FALSE দিন। (৯৯% ক্ষেত্রে 0 ব্যবহার করা হয়)।

### XLOOKUP 
	Formula - =XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found], [match_mode], [search_mode]) 

	a. lookup_value (যা খুঁজছেন): যে আইডি, নাম বা তথ্যের ওপর ভিত্তি করে ডাটা খুঁজতে চাই।

	b. lookup_array (যে কলামে আছে): খোঁজার বিষয়টি যে কলামে আছে, সেই কলামটি।

	c. return_array (যে কলামের রেজাল্ট চান): যে কলামে আপনার কাঙ্ক্ষিত উত্তরটি আছে, সেই কলামটি।

	d. [if_not_found] (ঐচ্ছিক): ডাটা না পাওয়া গেলে কী দেখাবে (যেমন: "Data Missing")।

	e. [match_mode] & [search_mode] (ঐচ্ছিক): বিশেষ ধরনের ম্যাচ বা ওপর/নিচ থেকে সার্চ করার জন্য ব্যবহৃত হয়।


### ফরম্যাটিং (Formatting)

 	-রো ও কলামের আকার নির্ধারণ: রো-এর উচ্চতা বা কলামের প্রস্থ সমন্বয় করতে Home > Format > Row Height অথবা Column Width নির্বাচন করুন।

 	-ডিফল্ট বা অটো সাইজ: সেলগুলোর আকার স্বয়ংক্রিয়ভাবে কনটেন্টের সাথে মিলিয়ে নিতে AutoFit অথবা আগের অবস্থায় ফেরাতে Default অপশন ব্যবহার করুন।

 	-ফরম্যাট কপি করা: একটি সেলের ফরম্যাটিং বা রঙের বিন্যাস অন্য সেলে প্রয়োগ করতে Format Painter ব্যবহার করুন।

	-ডেটা ও ফরম্যাট মোছা: কোনো সেলের তথ্য বা ডিজাইন পুরোপুরি মুছে ফেলতে Clear > Clear Formats অথবা Clear Contents অপশন বেছে নিন।

### freeze pane
	-রো ফ্রীজ করার জন্য যেই রো টা ফ্রীজ করতে চাই তার নিচের রো পর্যন্ত সিলেক্ট করতে হবে 
বা মাউস দিয়ে সেল পয়েন্ট করতে হবে।  এর পর ফ্রীজে মেনু থেকে ফ্রীজ করতে হবে।  

	- কলাম  ফ্রীজ করতে ও সেইম পদ্ধতি অবলম্বন করতে হবে।   

### Zoom Selection
	- সিলেক্টেড সেল গুলো Zoom করে দেখতে View মেনু থেকে Zoom to Selection 
  ### Cell Fill
	- To fill cell with random numbers we can use - =RANDBETWEEN(1, 100000)

### মিক্সড ডেটা থেকে টেক্সট ও নম্বর আলাদা করার সহজ নিয়ম:

	-প্রথমে যে সেলগুলোতে টেক্সট এবং নম্বর একসাথে মেশানো আছে, সেগুলো সিলেক্ট করুন।
	- কিবোর্ড থেকে Ctrl + G চাপুন, এতে Go To উইন্ডোটি ওপেন হবে। নিচের দিকে থাকা Special... অপশনে ক্লিক করুন এবং সেখান থেকে Constants বেছে নিন।

 	- এবার শুধু Text বক্সে টিক চিহ্ন দিন এবং বাকি অপশনগুলোর টিক তুলে দিন (Uncheck করুন)। এরপর OK চাপুন।

  	- এখন কিবোর্ড থেকে Ctrl + C চেপে কপি করুন এবং নতুন যে সেলে টেক্সটগুলো রাখতে চান, সেখানে গিয়ে পেস্ট করুন। 
  
  	- শুধু টেক্সটগুলো আলাদা হয়ে বসে যাবে। একইভাবে শুধু নম্বরগুলো আলাদা করতে চাইলে, কনস্ট্যান্টস অপশনে গিয়ে বাকিগুলো আনচেক করে কেবল Numbers বক্সে টিক দিয়ে কপি-পেস্ট করুন।

### For Auto fill Date
	- Enter date at the first cell in month/day/year format then drag down. 
### Count and CountA CountBlank
	- for getting better count we usually need to use COUNTA 
	- for getting blank cells use - COUNTBLANK
### Large, Small, Rank Functions
	- Use Large to get large number or amount from a list. 
	- Use small to get small or wort number or amount from a list. 
	- we can get Large 1,2,3 or worst 1,2,3 using k value in small function.
### Concat or & 
	- We can use to add two text like first name , 
  	last name using concat or & . use space between double quote. 
### Upper, lower and Proper
	- use proper function to change cases of text properly. 
### Extract Text
	- For extracting text use left, right and Mid Function.

### add check box
	- For adding checkbox into a cell and check / uncheck 
   value as TRUE / FALSE- need to active Developer option 
   and then from insert add check box. 
   Right click to edit checkbox size and format control.
   insert the cell link to show true/false.

### Deviation
	- Deviation % = (Actual − Plan) ÷ Plan × 100
                              ↑
                    সবসময় PLAN দিয়ে ভাগ
### Add Image or Logo
	- To add logo or Image into excel sheet use 
	Insert>Illustrations>Picture. 
   Merge the Cell size as you need the logo size. 
### Convert Column to Row
	- For converting column to row, Select entire sheet then copy
	adn Go to paste Special option, use transpose then ok. 

### Age and Time Calculation
	- Use TEXT(MOD(C8-B8,1),"h"" hrs ""m"" min""") for calculating time.
	- For age use - =DATEDIF(B11,C11,"Y") & " Years, " & DATEDIF(B11,C11,"YM") & " Months, " & DATEDIF(B11,C11,"MD") & " Days"
  
### Protect Sheet
	- For unprotect some column and Protect sheet firstly 
  select column which want to keep unprotected, go to format cell,
   uncheck the lock. Then right click the sheet 
   name>ProtectSheet>Enter Password>ok. 

### Filter and save
	- For filter data and save into a new file 
	use Advance filter option. open a new sheet> Filter>Advance Filter>
	Choose Copy to another location> Then select List range, Criterai and Copy to > Ok
### Data validation
	- To limit a cell text length, example - for 11
		Digit mobile number use Data Validation>Setting>Text Length.

### Seperate Text Number
	- For separating Text and Number from Mixed mode 
	 use Data> Text to column.

### Serial Number Input	
	- Best way to write / input serial number is 
		use =SEQUENCE(), Write digit in bracket as many you need 10 or 50.
		It has extra opportunity that if we delete row it will automatically 
		set the row nmumber with serial. 
		
### Extract G/ML from Material name
	-Add a New Column for G/ML then add below formula- 
		=TRIM(RIGHT(SUBSTITUTE(TRIM(C2), " ", REPT(" ", 100)), 100))
	-Change the C2 into A2 or into that Material Description Cell. 
	
### Add Page or Column header in every page
	- Page Setup> Print titles> Sheet > Rows to repeat at top> Select the rows 
		want to print in every page> Ok

### Print document in one page 
	- page Setup> Scale > Decrease / Increase
	
### Print Specific Area
	- To Print selected or specific area 
	- Select Print area > Page Setup > Print Area > Set Print Area> Print. 
	- To clear > Page Setup>Print Area> Clear print area. 
	
### Convert text into number
	- Choose a blank cell> put 1 > copy> Select that column want to convert>
		Paste Special> Select multiply> Ok. (Delete that 1)

### Remove non printable character from text

	- CLEAN অদৃশ্য কন্ট্রোল ক্যারেক্টার সরায়।
	- TRIM শুরু, শেষ এবং শব্দের মাঝের বাড়তি সাধারণ স্পেস ঠিক করে।
	- use =TRIM(CLEAN(proper(A2))) to remove extra space and invisible character. 
	
### Correct Spelling 
	- Review > Spelling> Yes> OK

### Convert number to right format inside pivot table 
	- Right Click on number> Value Field Setting > Number format> 
	Accounting> Decimal Places - 0> Ok
	
### Remove Grand Total from Pivot 
	- Design> Grand Total> Off for rows and Columns> OK

### Show sum value in Million
	- Right Click on number> Value Field Setting > Number format> Custom>
	 >in Type field enter -#,, "M" > ok 
	
### Download Demo Excel Data
	- Download Demo excel data to practice from Kaggle , Have different types of data.  https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting?resource=download
	
	