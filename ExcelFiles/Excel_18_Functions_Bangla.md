	
	
	# Excel-এর ১৮টি গুরুত্বপূর্ণ Function: সহজ বাংলা ব্যাখ্যা ও উদাহরণ

	নিচে প্রতিটি Excel Function-এর কাজ, ব্যবহার এবং ছোট উদাহরণ দেওয়া হলো।

	## ১. Data Cleaning Functions (ডেটা পরিষ্কার)

	### 1. TRIM() --- অতিরিক্ত Space দূর করা

	কোনো লেখার শুরু, শেষ এবং মাঝখানের অতিরিক্ত Space দূর করে।

	উদাহরণ:

	excel
	=TRIM(A2)
	

	A2: "  Ashraf   Ahmed  "

	ফলাফল: Ashraf Ahmed

	### 2. CLEAN() --- অপ্রয়োজনীয় অদৃশ্য Character দূর করা

	টেক্সটের মধ্যে থাকা অপ্রিন্টযোগ্য Character সরিয়ে দেয়।

	excel
	=CLEAN(A2)
	

	### 3. TEXT() --- Number-কে নির্দিষ্ট Format-এ দেখানো

	সংখ্যা বা Date-কে পছন্দমতো Format-এ দেখায়।

	excel
	=TEXT(A2,"dd-mmm-yyyy")
	

	ফলাফল: 31-Dec-2026

	excel
	=TEXT(B2,"#,##0.00")
	

	ফলাফল: 12,500.50

	## ২. Statistical Functions (পরিসংখ্যান)

	### 4. AVERAGE() --- গড় বের করা

	কয়েকটি সংখ্যার গড় নির্ণয় করে।

	excel
	=AVERAGE(B2:B10)
	

	### 5. MEDIAN() --- মধ্যক বের করা

	সংখ্যাগুলো ছোট থেকে বড় সাজালে মাঝের সংখ্যাটি বের করে।

	excel
	=MEDIAN(B2:B10)
	

	### 6. STDEV() --- Standard Deviation বের করা

	ডেটাগুলো গড় থেকে কতটা ছড়িয়ে আছে তা পরিমাপ করে।

	excel
	=STDEV(B2:B10)
	

	নোট: নতুন Excel-এ Sample Standard Deviation-এর জন্য STDEV.S() ব্যবহার করা
	হয়।

	### 7. CORREL() --- দুটি ডেটার সম্পর্ক বের করা

	দুটি ভিন্ন ডেটার মধ্যে সম্পর্ক কতটা তা পরিমাপ করে।

	excel
	=CORREL(A2:A10,B2:B10)
	

	ফলাফল 1 হলে Positive Relationship এবং -1 হলে Negative Relationship
	নির্দেশ করে।

	## ৩. Logical Functions (শর্ত যাচাই)

	### 8. IF() --- শর্ত অনুযায়ী ফলাফল দেওয়া

	শর্ত সত্য হলে একটি ফলাফল, মিথ্যা হলে অন্য ফলাফল দেয়।

	excel
	=IF(B2>=50,"Pass","Fail")
	

	B2-তে 60 থাকলে ফলাফল: Pass

	### 9. AND() --- সব শর্ত সত্য কি না যাচাই

	সবগুলো শর্ত সত্য হলেই TRUE দেয়।

	excel
	=AND(B2>=50,C2>=50)
	

	### 10. OR() --- যেকোনো একটি শর্ত সত্য কি না যাচাই

	কমপক্ষে একটি শর্ত সত্য হলেই TRUE দেয়।

	excel
	=OR(B2>=50,C2>=50)
	

	### 11. IFERROR() --- Error হলে বিকল্প ফলাফল দেখানো

	Formula-তে Error হলে নিজের পছন্দমতো ফলাফল দেখায়।

	excel
	=IFERROR(A2/B2,0)
	

	ভাগ করার সময় Error হলে 0 দেখাবে।

	## ৪. Lookup Functions (ডেটা খুঁজে বের করা)

	### 12. VLOOKUP() --- Vertical Lookup

	টেবিলের প্রথম Column-এ কোনো তথ্য খুঁজে অন্য Column থেকে ফলাফল নিয়ে আসে।

	excel
	=VLOOKUP(E2,A2:C10,3,FALSE)
	

	E2-এর Material Code খুঁজে তৃতীয় Column থেকে Material Description দেখাবে।

	### 13. INDEX + MATCH() --- Flexible Lookup

	MATCH দিয়ে অবস্থান খুঁজে INDEX দিয়ে সেই অবস্থানের ডেটা বের করে।

	excel
	=INDEX(C2:C10,MATCH(E2,A2:A10,0))
	

	E2-এর Material Code অনুযায়ী C Column থেকে তথ্য বের করবে।

	### 14. XLOOKUP() --- Modern Lookup

	একটি ডেটা খুঁজে তার সঙ্গে সম্পর্কিত অন্য ডেটা বের করে। VLOOKUP-এর তুলনায় বেশি
	Flexible।

	excel
	=XLOOKUP(E2,A2:A10,C2:C10,"Not Found")
	

	E2-এর Material Code খুঁজে C Column থেকে Description দেখাবে।

	## ৫. Calculation Functions (হিসাব-নিকাশ)

	### 15. SUMIFS() --- একাধিক শর্তে যোগফল

	একাধিক শর্ত পূরণ হলে সংশ্লিষ্ট সংখ্যাগুলোর যোগফল বের করে।

	excel
	=SUMIFS(D2:D100,A2:A100,"RM",B2:B100,"Pass")
	

	যেখানে A Column = RM এবং B Column = Pass, সেসব Row-এর D Column-এর পরিমাণ
	যোগ করবে।

	### 16. COUNTIFS() --- একাধিক শর্তে সংখ্যা গণনা

	একাধিক শর্ত অনুযায়ী কতগুলো Row রয়েছে তা গণনা করে।

	excel
	=COUNTIFS(A2:A100,"RM",B2:B100,"Pass")
	

	RM এবং Pass কতবার আছে তা গণনা করবে।

	### 17. SUBTOTAL() --- Filter করা ডেটার হিসাব

	Filtered Data অনুযায়ী যোগফল, গড়, গণনা ইত্যাদি বের করে।

	excel
	=SUBTOTAL(9,D2:D100)
	

	এখানে 9 অর্থ SUM। Filter করা অবস্থায় দৃশ্যমান Row-গুলোর যোগফল দেখাবে।

	### 18. SUMPRODUCT() --- একাধিক Array-এর গুণফলের যোগফল

	একই Row-এর দুটি বা একাধিক Range-এর মান গুণ করে সবগুলো যোগ করে।

	excel
	=SUMPRODUCT(B2:B10,C2:C10)
	

	যদি B Column = Quantity এবং C Column = Unit Price হয়, তাহলে মোট মূল্য বের
	হবে।

	------------------------------------------------------------------------

	## এক নজরে সব Function

	  Function        প্রধান কাজ
	  --------------- ------------------------
	  TRIM            অতিরিক্ত Space দূর
	  CLEAN           অপ্রয়োজনীয় Character দূর
	  TEXT            Number Format
	  AVERAGE         গড়
	  MEDIAN          মধ্যক
	  STDEV           Standard Deviation
	  CORREL          দুটি ডেটার সম্পর্ক
	  IF              শর্ত অনুযায়ী ফলাফল
	  AND             সব শর্ত সত্য
	  OR              যেকোনো একটি শর্ত সত্য
	  IFERROR         Error Handle
	  VLOOKUP         Vertical Lookup
	  INDEX + MATCH   Flexible Lookup
	  XLOOKUP         Modern Lookup
	  SUMIFS          একাধিক শর্তে যোগ
	  COUNTIFS        একাধিক শর্তে গণনা
	  SUBTOTAL        Filter অনুযায়ী হিসাব
	  SUMPRODUCT      গুণফলের যোগফল

	## Production Store-এ এগুলোর ব্যবহার

	আপনার Production Store-এর Excel কাজের ক্ষেত্রে কয়েকটি Function বিশেষভাবে
	কাজে লাগবে:

	-   **XLOOKUP:** Material Code দিয়ে Material Description বা Stock খুঁজতে।
	-   **SUMIFS:** নির্দিষ্ট Material ও Batch অনুযায়ী Stock Quantity বের করতে।
	-   **COUNTIFS:** কতগুলো Material বা Challan নির্দিষ্ট Status-এ আছে গণনা
		করতে।
	-   **IF:** Stock Available কি না যাচাই করতে।
	-   **IFERROR:** Lookup Error সুন্দরভাবে Handle করতে।
	-   **SUBTOTAL:** Filter করে দৃশ্যমান Stock-এর হিসাব বের করতে।
	-   **SUMPRODUCT:** Quantity × Rate দিয়ে মোট মূল্য বের করতে।

	**শেখার পরামর্শ:** প্রথমে IF, SUMIFS, COUNTIFS, XLOOKUP এবং IFERROR
	ভালোভাবে শিখুন। এই পাঁচটি Function আয়ত্ত করতে পারলে Excel-এর অনেক বাস্তব কাজ
	সহজ হয়ে যাবে।
