

	বইটিতে Excel-এর প্রতিটি গুরুত্বপূর্ণ কমান্ড, Formula, Keyboard Shortcut, উদাহরণ এবং Power Query-এর ব্যবহার অন্তর্ভুক্ত করা হয়েছে।


	Microsoft Excel-এ Data Cleaning

	শুরু থেকে বাস্তব প্রয়োগ

	একটি ব্যবহারিক বাংলা শিক্ষণ বই

	Beginner to Intermediate

	বইয়ের সূচিপত্র

	1.  Data Cleaning কী এবং কেন প্রয়োজন?
	2.  Excel Data-এর সাধারণ সমস্যা
	3.  Column Width ও Row Height ঠিক করা
	4.  Blank Rows ও Blank Cells পরিষ্কার করা
	5.  Duplicate Data Remove করা
	6.  অপ্রয়োজনীয় Formatting মুছে ফেলা
	7.  Text হিসেবে সংরক্ষিত Number-কে Number-এ রূপান্তর
	8.  সঠিক Number, Currency ও Date Formatting
	9.  UPPER, LOWER ও PROPER Function
	10.  TRIM ও CLEAN Function
	11.  Find & Replace
	12.  Spelling Check
	13.  Flash Fill-এর ব্যবহার
	14.  Text File থেকে Excel-এ Data Import
	15.  Excel Table তৈরি ও ব্যবহার
	16.  Pivot Table দিয়ে Data Analysis
	17.  Pivot Chart তৈরি ও Formatting
	18.  Power Query দিয়ে Data Cleaning
	19.  Folder থেকে একাধিক Excel File Combine
	20.  বাস্তব Data Cleaning Workflow ও অনুশীলন

	Microsoft Excel-এ Data Cleaning

	অধ্যায় ১: Data Cleaning কী এবং কেন প্রয়োজন?

	১.১ Data Cleaning কী?

	আমরা যখন Excel-এ কাজ করি, তখন সব সময় নিজের তৈরি করা Data নিয়ে কাজ করার সুযোগ হয় না।

	অনেক সময় আমাদের Data সংগ্রহ করতে হয়:

	-   SAP বা অন্য কোনো ERP Software থেকে।
	-   Internet থেকে Download করা Excel File থেকে।
	-   অন্য কোনো Department থেকে পাওয়া Spreadsheet থেকে।
	-   Supplier বা Customer-এর দেওয়া Excel File থেকে।
	-   বিভিন্ন System থেকে Export করা Report থেকে।

	এই Data-গুলোতে অনেক ধরনের সমস্যা থাকতে পারে।

	যেমন:

	-   একই তথ্য একাধিকবার থাকতে পারে।
	-   কিছু Row বা Cell ফাঁকা থাকতে পারে।
	-   Number, Text হিসেবে সংরক্ষিত থাকতে পারে।
	-   Date সঠিকভাবে Format করা নাও থাকতে পারে।
	-   একই নাম বিভিন্নভাবে লেখা থাকতে পারে।
	-   অপ্রয়োজনীয় Space থাকতে পারে।
	-   Formatting এলোমেলো থাকতে পারে।

	এই সমস্যাগুলো চিহ্নিত করে Data-কে সঠিক, পরিষ্কার, সামঞ্জস্যপূর্ণ এবং Analysis-এর উপযোগী করার প্রক্রিয়াকে Data Cleaning বলে।

	১.২ Data Cleaning কেন গুরুত্বপূর্ণ?

	ধরুন, আপনার কাছে একটি Sales Report রয়েছে।

	| Country | Sales |
	| --- | --- |
	| Bangladesh | 50,000 |
	| bangladesh | 30,000 |
	| BANGLADESH | 20,000 |

	আপনি যদি Pivot Table তৈরি করেন, তাহলে Excel এগুলোকে আলাদা Category হিসেবে দেখাতে পারে।

	ফলে Bangladesh-এর মোট Sales সঠিকভাবে উপস্থাপিত হবে না।

	Data Cleaning করার পর:

	| Country | Sales |
	| --- | --- |
	| Bangladesh | 50,000 |
	| Bangladesh | 30,000 |
	| Bangladesh | 20,000 |

	এখন Pivot Table সহজেই মোট Sales দেখাতে পারবে 100,000।

	মনে রাখবেন: ভুল Data দিয়ে সঠিক Analysis করা সম্ভব নয়। তাই Data Analysis শুরু করার আগে Data Cleaning অত্যন্ত গুরুত্বপূর্ণ।

	অধ্যায় ২: Excel Data-এর সাধারণ সমস্যা

	Data Cleaning শুরু করার আগে আমাদের জানতে হবে কী কী সমস্যা সাধারণত দেখা যায়।

	| সমস্যা | উদাহরণ |
	| --- | --- |
	| Inconsistent Column Width | লেখা সম্পূর্ণ দেখা যাচ্ছে না |
	| Blank Rows | মাঝখানে ফাঁকা Row |
	| Blank Cells | কিছু Cell-এ কোনো Value নেই |
	| Duplicate Data | একই Record একাধিকবার |
	| Inconsistent Case | BANGLADESH, bangladesh |
	| Extra Spaces | Bangladesh |
	| Number Stored as Text | 12345 Text হিসেবে আছে |
	| Incorrect Date Format | Date-এর পরিবর্তে 46000 |
	| Messy Formatting | অপ্রয়োজনীয় Color ও Border |
	| Incorrect Headers | Column Heading সঠিক নয় |
	| Line Breaks | একই Cell-এ একাধিক লাইন |
	| Spelling Errors | একই নামের বানান ভিন্ন |

	এগুলো ঠিক না করলে Formula, Pivot Table, Chart এবং Lookup Function ব্যবহারের সময় সমস্যা হতে পারে।

	অধ্যায় ৩: Column Width ও Row Height ঠিক করা

	অনেক সময় Excel Sheet খুললে দেখা যায়, Column ছোট হওয়ার কারণে সম্পূর্ণ Data দেখা যাচ্ছে না।

	এটি ঠিক করার জন্য AutoFit ব্যবহার করা হয়।


	৩.১ AutoFit Column Width

	ধাপগুলো:

	1.  Column A-এর Header-এর ওপর Mouse রাখুন।
	2.  Mouse-এর বাম Button চেপে ধরে প্রয়োজনীয় সব Column Select করুন।
	3.  যেকোনো দুটি Column-এর মাঝখানের Border-এ Mouse রাখুন।
	4.  যখন Double-headed Arrow দেখা যাবে, তখন Double Click করুন।

	Excel স্বয়ংক্রিয়ভাবে প্রতিটি Column-এর Width ঠিক করে দেবে।

	৩.২ AutoFit Row Height

	একইভাবে:

	1.  প্রয়োজনীয় Row Select করুন।
	2.  দুটি Row-এর মাঝখানের Border-এ Mouse রাখুন।
	3.  Double Click করুন।

	Excel-এর Home Tab থেকেও করতে পারবেন:

	Home → Format → AutoFit Column Width

	Home → Format → AutoFit Row Height

	Shortcut: কোনো নির্দিষ্ট AutoFit Shortcut ভিডিওতে দেওয়া হয়নি। Double Click পদ্ধতিটি দ্রুততম উপায় হিসেবে দেখানো হয়েছে।

	অধ্যায় ৪: Blank Rows ও Blank Cells পরিষ্কার করা

	৪.১ Blank Row কী?

	যে Row-তে কোনো Data নেই, সেটিকে Blank Row বলা হয়।

	উদাহরণ:

	| SL | Material | Quantity |
	| --- | --- | --- |
	| 1 | Bottle | 100 |
	| 2 | Cap | 200 |
	|  |  |  |
	| 3 | Label | 150 |
	|  |  |  |
	| 4 | Carton | 300 |

	এ ধরনের Blank Row Pivot Table এবং Data Analysis-এ সমস্যা তৈরি করতে পারে।

	৪.২ একসঙ্গে সব Blank Row Delete করা

	একটি বড় Dataset-এ শত শত Blank Row থাকতে পারে। একে একে Delete করা সময়সাপেক্ষ।

	Excel-এর Go To Special ব্যবহার করে একসঙ্গে সব Blank Cell Select করা যায়।


	ধাপে ধাপে পদ্ধতি:

	1.  সম্পূর্ণ Data Range Select করুন।
	2.  Keyboard থেকে Ctrl + G চাপুন।
	3.  Go To Window আসবে।
	4.  Special Button-এ Click করুন।
	5.  Blanks Select করুন।
	6.  OK চাপুন।
	7.  Home → Delete → Delete Sheet Rows নির্বাচন করুন।

	এখন নির্বাচিত Data Range-এর Blank থাকা Row-গুলো Delete হয়ে যাবে।

	গুরুত্বপূর্ণ সতর্কতা

	Go To Special → Blanks ব্যবহার করলে শুধু সম্পূর্ণ Blank Row নয়, আংশিক Blank Row-এর Cell-ও Select হতে পারে। Delete Sheet Rows দিলে সেই Row-এর অন্য Data-ও মুছে যাবে।

	তাই আগে নিশ্চিত করুন যে নির্বাচিত Blank Cell-গুলো সত্যিই সম্পূর্ণ ফাঁকা Row নির্দেশ করছে।

	৪.৩ সব Blank Cell-এ Zero বসানো

	ধরুন, আপনার Quantity Column-এ কিছু Cell ফাঁকা রয়েছে।

	| Material | Quantity |
	| --- | --- |
	| Bottle | 100 |
	| Cap |  |
	| Label | 150 |
	| Carton |  |

	আপনি যদি সব Blank Cell-এ Zero বসাতে চান:

	ধাপ:

	1.  প্রয়োজনীয় Column বা Data Range Select করুন।
	2.  Ctrl + G চাপুন।
	3.  Special → Blanks → OK।
	4.  Keyboard থেকে 0 লিখুন।
	5.  Ctrl + Enter চাপুন।

	এখন সব নির্বাচিত Blank Cell-এ একসঙ্গে Zero বসে যাবে।

	মনে রাখবেন, সব Blank Cell-এ Zero বসানো সবসময় সঠিক নয়। ব্যবসায়িক অর্থ অনুযায়ী Blank এবং Zero-এর পার্থক্য বুঝে সিদ্ধান্ত নিতে হবে।

	অধ্যায় ৫: Duplicate Data Remove করা

	৫.১ Duplicate Data কী?

	যখন একই Record একাধিকবার থাকে, তখন তাকে Duplicate Data বলা হয়।

	উদাহরণ:

	| Material Code | Material | Quantity |
	| --- | --- | --- |
	| 1001 | Bottle | 500 |
	| 1002 | Cap | 300 |
	| 1001 | Bottle | 500 |
	| 1003 | Label | 200 |

	এখানে প্রথম ও তৃতীয় Record সম্পূর্ণ একই।

	এটি Remove না করলে Analysis-এ Quantity বেশি দেখাতে পারে।

	৫.২ Remove Duplicates ব্যবহার



	ধাপ:

	1.  Data-এর ভেতরে যেকোনো Cell Select করুন।
	2.  Data Tab-এ যান।
	3.  Remove Duplicates-এ Click করুন।
	4.  My Data Has Headers অপশনটি Tick দিন।
	5.  সব Column Select করুন।
	6.  OK চাপুন।

	Excel জানাবে কতগুলো Duplicate Record পাওয়া গেছে এবং Remove হয়েছে।

	৫.৩ Exact Duplicate ও Partial Duplicate

	এখানে একটি গুরুত্বপূর্ণ বিষয় রয়েছে।

	Exact Duplicate: সব Column-এর Data একই।

	Partial Duplicate: শুধু নির্দিষ্ট Column-এর Data একই।

	যেমন, Material Code একই হলে Duplicate হিসেবে ধরতে চাইলে শুধু Material Code Column নির্বাচন করবেন।

	তবে Quantity বা Date ভিন্ন হলে সেটি আসলেই Duplicate কি না, আগে যাচাই করা প্রয়োজন।

	অধ্যায় ৬: অপ্রয়োজনীয় Formatting মুছে ফেলা

	অনেক সময় Internet বা অন্য Excel File থেকে Data Copy করলে বিভিন্ন ধরনের Formatting চলে আসে।

	যেমন:

	-   Background Color
	-   Border
	-   Bold Text
	-   অপ্রয়োজনীয় Font
	-   বিভিন্ন Cell-এর বিভিন্ন Style

	এগুলো পরিষ্কার করার জন্য:

	1.  Data-এর মধ্যে যেকোনো Cell Select করুন।
	2.  Ctrl + A চাপুন।
	3.  Home Tab-এ যান।
	4.  Editing Group থেকে Clear নির্বাচন করুন।
	5.  Clear Formats-এ Click করুন।



	এতে Data থাকবে, কিন্তু Formatting মুছে যাবে।

	সতর্কতা: Clear Formats ব্যবহার করলে Number, Date বা Currency-এর মতো Formatting-ও মুছে যাবে। তাই প্রয়োজন অনুযায়ী আবার Format প্রয়োগ করতে হবে।

	অধ্যায় ৭: Number Stored as Text ঠিক করা

	৭.১ সমস্যাটি কী?

	Excel-এ অনেক সময় Number দেখতে Number-এর মতো হলেও প্রকৃতপক্ষে সেটি Text হিসেবে সংরক্ষিত থাকে।

	উদাহরণ:

	| Value | অবস্থা |
	| --- | --- |
	| 1000 | Number |
	| 2000 | Number |
	| '3000 | Text |
	| '4000 | Text |

	Text হিসেবে সংরক্ষিত Number-এর কারণে SUM, AVERAGE এবং অন্যান্য Mathematical Formula সঠিকভাবে কাজ নাও করতে পারে।

	সাধারণত Text বামদিকে এবং Number ডানদিকে Align থাকে। অনেক সময় Cell-এর কোণে সবুজ Triangle দেখা যায়।

	৭.২ Convert to Number

	যদি একটি বা দুটি Cell-এ সমস্যা থাকে:

	1.  Cell Select করুন।
	2.  সবুজ Warning Icon-এ Click করুন।
	3.  Convert to Number নির্বাচন করুন।

	৭.৩ Paste Special দিয়ে একসঙ্গে Convert

	যদি শত শত Number Text হিসেবে থাকে, তাহলে একটি দ্রুত পদ্ধতি রয়েছে।

	ধাপ:

	1.  যেকোনো ফাঁকা Cell-এ 1 লিখুন।
	2.  Cell-টি Copy করুন (Ctrl + C)।
	3.  যেসব Text Number ঠিক করতে চান, সেগুলো Select করুন।
	4.  Home → Paste → Paste Special নির্বাচন করুন।
	5.  Operation থেকে Multiply নির্বাচন করুন।
	6.  OK চাপুন।

	কারণ:

	\\\[ \\text{Text Number} \\times 1 = \\text{Number} \\\]

	Excel অনেক ক্ষেত্রে এভাবে Text Number-কে প্রকৃত Number-এ রূপান্তর করে।

	অধ্যায় ৮: Number, Currency ও Date Formatting

	Data Cleaning-এর অন্যতম গুরুত্বপূর্ণ কাজ হলো সঠিক Number Format ব্যবহার করা।

	৮.১ Number Format

	ধরুন, Units Sold Column-এ নিচের Value রয়েছে:

	| Units Sold |
	| --- |
	| 100 |
	| 250 |
	| 350 |

	এখানে Number Format ব্যবহার করা উচিত।

	Home → Number → Number

	প্রয়োজনে Decimal Places শূন্য করে দিতে পারেন।

	৮.২ Currency Format ও Accounting Format

	Excel-এ Currency এবং Accounting দুটি Format রয়েছে।

	| বিষয় | Currency | Accounting |
	| --- | --- | --- |
	| Currency Symbol | সংখ্যার পাশে | বামদিকে Align |
	| Decimal | সংখ্যার সঙ্গে | একইভাবে Align |
	| Presentation | সাধারণ | Financial Report-এ সুবিধাজনক |

	Accounting Format-এর একটি সুবিধা হলো, বিভিন্ন সংখ্যার Decimal Position এবং Currency Symbol সুন্দরভাবে Align থাকে।

	একাধিক Column একসঙ্গে Format করতে:

	1.  প্রয়োজনীয় Column Select করুন।
	2.  Ctrl + 1 চাপুন।
	3.  Format Cells Window আসবে।
	4.  Accounting Select করুন।
	5.  Decimal Places প্রয়োজনমতো নির্ধারণ করুন।
	6.  OK চাপুন।

	৮.৩ Excel Date কীভাবে কাজ করে?

	Excel মূলত Date-কে Serial Number হিসেবে সংরক্ষণ করে।

	Excel-এর Date System অনুযায়ী:

	-   1 = 1 January 1900
	-   2 = 2 January 1900
	-   পরবর্তী প্রতিটি দিন সংখ্যার সঙ্গে যুক্ত হয়।

	তাই কোনো Date Column-এ যদি 46000-এর মতো সংখ্যা দেখা যায়, তাহলে সেটি Date Serial Number হতে পারে।

	সমাধান:

	1.  Date Column Select করুন।
	2.  Home → Number Format নির্বাচন করুন।
	3.  Short Date নির্বাচন করুন।

	এখন Serial Number-এর পরিবর্তে Date দেখা যাবে।

	অধ্যায় ৯: UPPER, LOWER ও PROPER Function

	একটি Dataset-এ একই ধরনের Text বিভিন্নভাবে লেখা থাকলে তা ঠিক করার জন্য Excel-এর Text Function ব্যবহার করা হয়।

	তিনটি গুরুত্বপূর্ণ Function:

	| Function | কাজ |
	| --- | --- |
	| UPPER | সব অক্ষর Capital করে |
	| LOWER | সব অক্ষর Small করে |
	| PROPER | প্রতিটি শব্দের প্রথম অক্ষর Capital করে |

	৯.১ UPPER Function

	Formula:

	\=UPPER(A2)

	উদাহরণ:

	bangladesh → BANGLADESH

	৯.২ LOWER Function

	Formula:

	\=LOWER(A2)

	উদাহরণ:

	BANGLADESH → bangladesh

	৯.৩ PROPER Function

	Formula:

	\=PROPER(A2)

	উদাহরণ:

	BANGLADESH → Bangladesh

	unilever bangladesh → Unilever Bangladesh

	৯.৪ Formula দিয়ে সম্পূর্ণ Column ঠিক করা

	ধরুন B Column-এ Country Name রয়েছে।

	C2 Cell-এ লিখুন:

	\=PROPER(B2)

	Enter চাপুন।

	এরপর Cell-এর নিচের ডান কোণে থাকা Fill Handle-এ Double Click করুন।

	Formula পুরো Column-এ Copy হয়ে যাবে।

	অধ্যায় ১০: TRIM ও CLEAN Function

	এ দুটি Function Data Cleaning-এর জন্য অত্যন্ত গুরুত্বপূর্ণ।

	১০.১ TRIM Function

	কোনো Text-এর শুরুতে বা শেষে অপ্রয়োজনীয় Space থাকলে TRIM Function ব্যবহার করা হয়।

	Formula:

	\=TRIM(A2)

	উদাহরণ:

	মূল Data:

	Bangladesh

	Result:

	Bangladesh

	TRIM সাধারণত শুরু ও শেষের অতিরিক্ত Space এবং শব্দের মধ্যকার অতিরিক্ত সাধারণ Space সরিয়ে দেয়।

	১০.২ CLEAN Function

	কোনো Text-এর মধ্যে Non-printing Character থাকলে CLEAN Function ব্যবহার করা হয়।

	যেমন, কিছু Data-তে Line Break বা অদৃশ্য Control Character থাকতে পারে।

	Formula:

	\=CLEAN(A2)

	১০.৩ তিনটি Function একসঙ্গে ব্যবহার

	অনেক সময় একই সঙ্গে Case, Space এবং Non-printing Character ঠিক করতে হয়।

	তখন:

	\=TRIM(CLEAN(PROPER(B2)))

	এই Formula-তে:

	1.  PROPER Text-এর Case ঠিক করবে।
	2.  CLEAN Non-printing Character সরাবে।
	3.  TRIM অতিরিক্ত Space সরাবে।

	এভাবে একটি Formula দিয়েই অনেক সমস্যা সমাধান করা যায়।

	১০.৪ Formula-এর পরিবর্তে Final Value রাখা

	ধরুন, আপনি একটি Helper Column-এ Formula দিয়ে Data Clean করেছেন।

	এখন মূল Column Delete করলে Formula-তে Reference Error আসতে পারে।

	সমাধান:

	1.  Clean করা Column Copy করুন।
	2.  প্রয়োজনীয় Column বা Range Select করুন।
	3.  Paste Special → Values নির্বাচন করুন।
	4.  এখন Formula-এর পরিবর্তে শুধু Result থাকবে।
	5.  পুরোনো Column নিরাপদে Delete করতে পারবেন।

	মনে রাখুন

	Ctrl + C → Paste Special → Values

	অধ্যায় ১১: Find & Replace

	একটি Dataset-এ একই তথ্য বিভিন্নভাবে লেখা থাকলে Find & Replace ব্যবহার করা যায়।

	উদাহরণ:

	USA-কে United States অথবা নির্দিষ্টভাবে USA-কে Capital Letter-এ ঠিক করতে চান।

	ধাপ:

	1.  প্রয়োজনীয় Column Select করুন।
	2.  Ctrl + H চাপুন।
	3.  Find What-এ পুরোনো Text লিখুন।
	4.  Replace With-এ নতুন Text লিখুন।
	5.  Replace All চাপুন।

	উদাহরণ:

	| Find What | Replace With |
	| --- | --- |
	| usa | USA |
	| U.S.A. | USA |
	| BD | Bangladesh |

	সতর্কতা: Find & Replace করার আগে কোন Text Replace হবে তা যাচাই করুন। প্রয়োজনে Options থেকে Match case এবং Match entire cell contents ব্যবহার করুন।

	অধ্যায় ১২: Spelling Check

	একটি Dataset-এ একই শব্দের বানান ভিন্ন হলে Pivot Table বা Summary Report-এ আলাদা Category তৈরি হতে পারে।

	উদাহরণ:

	-   Government
	-   Goverment

	দুটো দেখতে কাছাকাছি হলেও Excel এগুলোকে আলাদা Text হিসেবে গণ্য করবে।

	সমাধান:

	1.  Review Tab-এ যান।
	2.  Spelling নির্বাচন করুন।
	3.  Excel ভুল বানান শনাক্ত করলে Suggestion দেখাবে।
	4.  প্রয়োজন অনুযায়ী Change নির্বাচন করুন।

	Keyboard Shortcut:

	F7

	অধ্যায় ১৩: Excel Table তৈরি করা

	Data Cleaning শেষ হলে Dataset-কে Excel Table-এ রূপান্তর করা একটি ভালো অভ্যাস।

	১৩.১ Table তৈরি

	1.  Data-এর ভেতরে Click করুন।
	2.  Ctrl + T চাপুন।
	3.  Excel Data Range শনাক্ত করবে।
	4.  My Table Has Headers Tick দিন।
	5.  OK চাপুন।



	১৩.২ Table-এর নাম পরিবর্তন

	Table তৈরি হলে Table Design Tab আসবে।

	Properties Group থেকে Table Name পরিবর্তন করতে পারবেন।

	উদাহরণ:

	Table1 পরিবর্তন করে:

	Sales\_Data

	Table Name-এর মধ্যে Space ব্যবহার করা যায় না। তাই Underscore ব্যবহার করা হয়।

	১৩.৩ Table কেন ব্যবহার করবেন?

	Excel Table-এর কিছু গুরুত্বপূর্ণ সুবিধা:

	-   নতুন Row যোগ করলে Table স্বয়ংক্রিয়ভাবে Expand হতে পারে।
	-   Formula সহজে ব্যবহার করা যায়।
	-   Filter ও Sort সুবিধা পাওয়া যায়।
	-   Pivot Table ও Chart-এর জন্য Dynamic Source হিসেবে ব্যবহার করা যায়।
	-   Structured Reference ব্যবহার করা যায়।

	অধ্যায় ১৪: Flash Fill — Excel-এর অসাধারণ একটি Tool

	Flash Fill এমন একটি Tool, যা আপনার দেওয়া উদাহরণ থেকে Pattern বুঝে বাকি Data পূরণ করতে পারে।

	বিশেষ করে নাম, কোড, Text Formatting এবং Data Rearrangement-এর ক্ষেত্রে এটি খুব কার্যকর।

	১৪.১ একটি উদাহরণ

	ধরুন, Employee Name Column-এ রয়েছে:

	| Original Name | Desired Name |
	| --- | --- |
	| JUAREZ JOSE | Jose Juarez |
	| SMITH JOHN | John Smith |
	| RAHMAN ASHRAF | Ashraf Rahman |

	আমরা চাই নামের অবস্থান পরিবর্তন করতে এবং Proper Case করতে।

	ধাপ:

	1.  পাশের নতুন Column-এ প্রথম নামটি সঠিকভাবে লিখুন।
	2.  নিচের Row-তে দ্বিতীয় নামটি লিখতে শুরু করুন।
	3.  Excel Pattern বুঝে নিচের Data Suggestion দেখাবে।
	4.  Enter চাপুন।

	অথবা:

	প্রথম Result লিখে Ctrl + E চাপুন।



	১৪.২ Flash Fill-এর তিনটি পদ্ধতি

	-   Ctrl + E চাপুন।
	-   দ্বিতীয় Row-তে Example লিখে Suggestion এলে Enter চাপুন।
	-   Data Tab → Flash Fill নির্বাচন করুন।

	১৪.৩ Flash Fill কোথায় ব্যবহার করবেন?

	-   First Name ও Last Name আলাদা করা।
	-   নামের অবস্থান পরিবর্তন।
	-   Text-এর Case পরিবর্তন।
	-   Code থেকে নির্দিষ্ট অংশ বের করা।
	-   একই ধরনের Text Pattern তৈরি করা।

	বিশেষ দ্রষ্টব্য: Flash Fill Pattern অনুসরণ করে Result তৈরি করে; এটি সাধারণ Formula নয়। Source Data পরিবর্তিত হলে Result নিজে থেকে Update হবে না।

	অধ্যায় ১৫: Text File থেকে Excel-এ Data Import

	অনেক সময় কোনো Software থেকে .txt File Export করা হয়।

	এ ধরনের File-এ Data বিভিন্ন Delimiter দিয়ে আলাদা করা থাকে।

	যেমন:

	Employee Name;Hire Date;Salary;Department

	JOSE JUAREZ;01/01/2025;30000;Sales

	JOHN SMITH;05/02/2025;35000;HR

	এখানে Semicolon (;) হলো Delimiter।

	১৫.১ Text Import Wizard ব্যবহার

	ধাপ:

	1.  Excel খুলুন।
	2.  File → Open নির্বাচন করুন।
	3.  Text File খুঁজে বের করুন।
	4.  File Type থেকে All Files নির্বাচন করতে হতে পারে।
	5.  Text File Open করুন।
	6.  Text Import Wizard আসবে।
	7.  Delimited নির্বাচন করুন।
	8.  My Data Has Headers Tick দিন।
	9.  Next চাপুন।
	10.  Delimiter হিসেবে Semicolon নির্বাচন করুন।
	11.  Preview দেখে নিন।
	12.  Finish চাপুন।

	এখন Text File-এর Data আলাদা আলাদা Column-এ চলে আসবে।


	এরপর প্রয়োজন অনুযায়ী:

	-   Column Width ঠিক করুন।
	-   Date Format ঠিক করুন।
	-   Currency Format প্রয়োগ করুন।
	-   Flash Fill দিয়ে নাম পরিষ্কার করুন।
	-   Excel Table তৈরি করুন।

	অধ্যায় ১৬: Pivot Table দিয়ে Data Analysis

	Data Cleaning করার মূল উদ্দেশ্যগুলোর একটি হলো সঠিকভাবে Data Analysis করা।

	Pivot Table ব্যবহার করে খুব সহজেই বড় Dataset-এর Summary তৈরি করা যায়।

	১৬.১ Pivot Table তৈরি

	1.  Clean করা Excel Table-এর মধ্যে Click করুন।
	2.  Table Design → Summarize with PivotTable নির্বাচন করুন।
	3.  New Worksheet নির্বাচন করুন।
	4.  OK চাপুন।

	১৬.২ Pivot Table-এর চারটি প্রধান Area

	| Area | কাজ |
	| --- | --- |
	| Filters | পুরো Report Filter করা |
	| Columns | Column অনুযায়ী Data সাজানো |
	| Rows | Row অনুযায়ী Category সাজানো |
	| Values | Sum, Count, Average ইত্যাদি হিসাব |

	১৬.৩ উদাহরণ: Country অনুযায়ী Gross Sales

	ধরুন আপনার Dataset-এ Country এবং Gross Sales Column রয়েছে।

	Pivot Table-এ:

	-   Country → Rows
	-   Gross Sales → Values

	এখন প্রতিটি Country-এর মোট Gross Sales দেখতে পারবেন।



	যদি Data আগে Clean না করা হতো, তাহলে Blank Category, Duplicate Record এবং Inconsistent Country Name-এর কারণে Report ভুল বা বিভ্রান্তিকর হতে পারত।

	অধ্যায় ১৭: Pivot Chart তৈরি ও Formatting

	Pivot Table থেকে সহজেই Pivot Chart তৈরি করা যায়।

	১৭.১ Pivot Chart তৈরি

	1.  Pivot Table Select করুন।
	2.  Insert → PivotChart নির্বাচন করুন।
	3.  Column Chart নির্বাচন করুন।
	4.  OK চাপুন।

	১৭.২ Chart পরিষ্কার ও সুন্দর করা

	একটি Professional Chart তৈরি করতে কয়েকটি কাজ করতে পারেন:

	১. Field Buttons Hide করা

	Chart-এর ওপর Right Click করুন।

	Hide All Field Buttons on Chart নির্বাচন করুন।

	২. Legend Remove করা

	যদি Legend প্রয়োজন না হয়, তাহলে সেটি Select করে Delete করুন।

	৩. Data Labels যোগ করা

	Chart-এর Bar-এর ওপর Right Click করে Add Data Labels নির্বাচন করুন।

	৪. Bar-এর Width পরিবর্তন

	Format Data Series → Gap Width থেকে Bar-এর Width পরিবর্তন করতে পারবেন।

	৫. Grand Total বন্ধ করা

	Pivot Table-এর Design Tab → Grand Totals → Off for Rows and Columns।

	১৭.৩ Custom Number Formatting

	ধরুন, আপনার Sales-এর পরিমাণ:

	27,000,000

	আপনি এটিকে ছোট করে:

	27m

	দেখাতে চান।

	Pivot Table-এর Value Field Settings → Number Format → Custom-এ গিয়ে ব্যবহার করতে পারেন:

	£0,,"m"

	এখানে:

	-   £ Currency Symbol।
	-   ,, সংখ্যাকে Million Scale-এ দেখায়।
	-   "m" Million নির্দেশ করে।

	বাংলাদেশি টাকার ক্ষেত্রে:

	৳0,,"m"

	তবে এটি শুধু Display Format পরিবর্তন করে; প্রকৃত Value পরিবর্তন করে না।

	অধ্যায় ১৮: Power Query দিয়ে Data Cleaning

	Excel-এর Formula ও Command দিয়ে Data Cleaning করা যায়। তবে Microsoft Excel-এ আরও শক্তিশালী একটি Tool রয়েছে, যার নাম Power Query।

	Power Query ব্যবহার করে:

	-   Blank Rows Remove করা যায়।
	-   Duplicate Data Remove করা যায়।
	-   Column Split করা যায়।
	-   Find & Replace করা যায়।
	-   Text Trim ও Clean করা যায়।
	-   Data Type পরিবর্তন করা যায়।
	-   একাধিক File Combine করা যায়।
	-   নতুন Data যুক্ত হলে Refresh করা যায়।

	১৮.১ Power Query কীভাবে খুলবেন?

	Excel-এর Data Tab-এ যান।

	Get Data → From File → From Folder

	এখানে একটি Folder নির্বাচন করে সেই Folder-এর সব File Import করার সুযোগ রয়েছে।



	১৮.২ Power Query Editor

	Folder নির্বাচন করার পর Excel সেই Folder-এর File-গুলো দেখাবে।

	এখানে দুটি গুরুত্বপূর্ণ Option রয়েছে:

	-   Combine
	-   Transform Data

	Transform Data নির্বাচন করলে Power Query Editor খুলবে।

	১৮.৩ Power Query Editor-এর গুরুত্বপূর্ণ কাজ

	| কাজ | কোথায় পাবেন |
	| --- | --- |
	| Column Remove | Right Click → Remove |
	| Blank Rows Remove | Home → Remove Rows |
	| Column Split | Transform → Split Column |
	| Trim | Transform → Format → Trim |
	| Clean | Transform → Format → Clean |
	| Uppercase | Transform → Format → UPPERCASE |
	| Lowercase | Transform → Format → lowercase |
	| Capitalize Each Word | Transform → Format → Capitalize Each Word |
	| Data Type Change | Column Header-এর Data Type Icon |

	১৮.৪ Column Split করা

	ধরুন, Trip Column-এ রয়েছে:

	101 - Cox's Bazar

	102 - Sylhet

	103 - Sajek

	আপনি চান Trip Code এবং Trip Name আলাদা Column-এ থাকুক।

	ধাপ:

	1.  Trip Column Select করুন।
	2.  Transform Tab-এ যান।
	3.  Split Column → By Delimiter নির্বাচন করুন।
	4.  Delimiter হিসেবে Dash (-) নির্বাচন করুন।
	5.  OK চাপুন।

	এখন দুটি Column তৈরি হবে।

	Column-এর নাম দিন:

	-   Trip Code
	-   Trip Name

	এরপর Trip Name Column-এ Trim প্রয়োগ করুন।

	অধ্যায় ১৯: Folder থেকে একাধিক Excel File Combine করা

	এটি Power Query-এর সবচেয়ে কার্যকর সুবিধাগুলোর একটি।

	ধরুন, আপনার কাছে তিন বছরের Sales Data রয়েছে।

	Sales Data Folder

	Sales\_Data\_2017.xlsx

	Sales\_Data\_2018.xlsx

	Sales\_Data\_2019.xlsx

	Power Query

	Combine Files + Clean Data

	Master Sales Data

	2017 + 2018 + 2019

	Pivot Table & Dashboard

	১৯.১ Folder Connection তৈরি

	1.  নতুন Excel Workbook খুলুন।
	2.  Data Tab নির্বাচন করুন।
	3.  Get Data → From File → From Folder নির্বাচন করুন।
	4.  Sales Data Folder নির্বাচন করুন।
	5.  OK চাপুন।

	Excel Folder-এর সব File শনাক্ত করবে।

	১৯.২ Transform Data নির্বাচন

	এখন Transform Data-তে Click করুন।

	Power Query Editor খুলবে।

	এখানে Folder-এর File List দেখা যাবে।

	১৯.৩ Combine Files

	যদি সব File-এর Structure একই হয়, তাহলে Combine ব্যবহার করুন।

	উদাহরণ:

	-   একই Column Heading।
	-   একই ধরনের Data।
	-   একই Worksheet Structure।

	Combine করলে সব File-এর Data একসঙ্গে চলে আসবে।

	১৯.৪ Data Cleaning

	এখন প্রয়োজন অনুযায়ী:

	-   অপ্রয়োজনীয় Source Name Column Remove করুন।
	-   Data Type যাচাই করুন।
	-   Trip Column Split করুন।
	-   Trim প্রয়োগ করুন।
	-   Column Heading পরিবর্তন করুন।

	১৯.৫ Close & Load

	Data Cleaning শেষ হলে:

	Home → Close & Load

	প্রয়োজনে Pivot Table Report তৈরি করে Load করতে পারবেন।

	অধ্যায় ২০: নতুন File যোগ হলে Automatic Refresh

	ধরুন, আপনার Folder-এ আগে ছিল:

	-   Sales\_Data\_2017.xlsx
	-   Sales\_Data\_2018.xlsx

	এখন নতুন File যোগ করলেন:

	\- Sales\_Data\_2019.xlsx

	আপনাকে আবার নতুন করে Power Query তৈরি করতে হবে না।

	কারণ Power Query ইতোমধ্যে Folder-এর সঙ্গে Connection তৈরি করেছে।

	আপনার কাজ:

	1.  নতুন Excel File একই Folder-এ রাখুন।
	2.  Master Excel Workbook খুলুন।
	3.  Data Tab-এ যান।
	4.  Refresh All চাপুন।

	Power Query Folder থেকে নতুন File-এর Data-ও Import করবে।

	এরপর Pivot Table Refresh করলে নতুন Data Analysis-এ যুক্ত হবে।

	মনে রাখবেন

	Power Query-এর Folder Connection নতুন File শনাক্ত করতে পারে, তবে এটি সবসময় স্বয়ংক্রিয়ভাবে নিজে Refresh হয় না। নতুন File যুক্ত হওয়ার পর Refresh All করতে হবে। Pivot Table ও Query Connection-এর Refresh Settings-ও ঠিকভাবে Configure থাকতে হবে।

	অধ্যায় ২১: Data Cleaning-এর সম্পূর্ণ Workflow

	বাস্তব অফিসে Data Cleaning করার সময় নিচের ধারাবাহিকতা অনুসরণ করতে পারেন।

	Professional Data Cleaning Process

	1.  Data Import

	SAP, ERP, CSV, TXT অথবা Excel File থেকে Data সংগ্রহ।

	2.  Initial Inspection

	Blank Row, Duplicate, Incorrect Format এবং Missing Data চিহ্নিত করা।

	3.  Structural Cleaning

	Column Width, Row Height এবং Blank Row ঠিক করা।

	4.  Data Cleaning

	Duplicate Remove, TRIM, CLEAN, PROPER, Find & Replace।

	5.  Data Type Correction

	Number, Date ও Currency Format ঠিক করা।

	6.  Validation

	Spelling, Missing Value এবং Data Consistency যাচাই।

	7.  Convert to Table

	Ctrl + T দিয়ে Data-কে Table-এ রূপান্তর।

	8.  Data Analysis

	Pivot Table, Pivot Chart এবং Dashboard তৈরি।

	9.  Automation

	নিয়মিত কাজের জন্য Power Query ব্যবহার।

	অধ্যায় ২২: গুরুত্বপূর্ণ Keyboard Shortcuts

	| Shortcut | কাজ |
	| --- | --- |
	| Ctrl + A | Data Select |
	| Ctrl + G | Go To |
	| Ctrl + H | Find & Replace |
	| Ctrl + T | Create Table |
	| Ctrl + E | Flash Fill |
	| Ctrl + 1 | Format Cells |
	| Ctrl + C | Copy |
	| Ctrl + Z | Undo |
	| Ctrl + Shift + Plus | Insert Row/Column |
	| Ctrl + Shift + ↓ | নিচের Data Select |
	| F7 | Spelling Check |
	| Ctrl + Enter | Selected Cell-এ একই Value বসানো |

	অধ্যায় ২৩: নিজের দক্ষতা যাচাই করুন

	নিচের অনুশীলনগুলো নিজে Excel-এ করে দেখুন।

	Data Cleaning Quiz

	0/5 উত্তর

	প্রশ্ন 1. একটি Column-এর সব লেখা Proper Case করতে কোন Function ব্যবহার করবেন?

	UPPER

	LOWER

	PROPER

	CLEAN

	প্রশ্ন 2. একসঙ্গে সব Blank Cell-এ Zero বসাতে কোন Shortcut ব্যবহার করবেন?

	Ctrl + H

	Ctrl + Enter

	Ctrl + T

	Ctrl + E

	প্রশ্ন 3. Text হিসেবে থাকা Number-কে দ্রুত Number-এ রূপান্তর করতে কোন Paste Special Operation ব্যবহার করা হয়েছে?

	Add

	Subtract

	Multiply

	Divide

	প্রশ্ন 4. অতিরিক্ত Space সরাতে কোন Function ব্যবহার করবেন?

	TRIM

	UPPER

	SUM

	COUNT

	প্রশ্ন 5. একাধিক Excel File একই Folder থেকে Combine করতে কোন Tool ব্যবহার করবেন?

	Flash Fill

	Data Validation

	Power Query

	Conditional Formatting

	উত্তর জমা দিন

	সমাপনী কথা

	Excel শেখার ক্ষেত্রে শুধু Formula জানা যথেষ্ট নয়। একটি ভালো Excel ব্যবহারকারীকে Data সংগ্রহ, Data Cleaning, Data Validation এবং Data Analysis—সবগুলো ধাপ সম্পর্কে জানতে হয়।

	বিশেষ করে যারা Logistics, Inventory, Production, Supply Chain, Finance অথবা Reporting-এর কাজে Excel ব্যবহার করেন, তাদের জন্য Data Cleaning অত্যন্ত গুরুত্বপূর্ণ।

	একটি ভালো Data Cleaning Process আপনাকে:

	-   ভুল Analysis থেকে রক্ষা করবে।
	-   সময় বাঁচাবে।
	-   Report-এর Accuracy বাড়াবে।
	-   Pivot Table ও Dashboard আরও কার্যকর করবে।
	-   নিয়মিত কাজ Automation করতে সাহায্য করবে।

	মনে রাখবেন: Garbage In, Garbage Out।

	অর্থাৎ, ভুল বা অপরিষ্কার Data দিয়ে কখনো নির্ভরযোগ্য Report তৈরি করা সম্ভব নয়।