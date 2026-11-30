

<div align="center">

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 1076" width="1200" height="1076" role="img" aria-labelledby="t d">
<title id="t">ShopForge poster: request pipeline, transactional checkout, server-side pricing and data model</title>
<desc id="d">A request travels from the React client through HTTPS, CORS, JWT, role checks, controller, service and EF Core to SQL Server and back as a data, message, status envelope. Checkout creates the order, reduces stock and clears the cart in one transaction. A receipt shows a 200 dollar cart with a 25 percent coupon, 18 dollar express shipping and 8 percent tax totalling 180 dollars.</desc>
<defs>
<pattern id="grid" width="40" height="40" patternUnits="userSpaceOnUse"><path d="M40 0H0V40" fill="none" stroke="#17304D" stroke-width="1"/></pattern>
<linearGradient id="fadeTop" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#0F2238" stop-opacity="0"/><stop offset="1" stop-color="#0F2238" stop-opacity="0.9"/></linearGradient>
<marker id="arr" viewBox="0 0 10 10" refX="7" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10z" fill="#F5B13D"/></marker>
</defs>
<rect width="1200" height="1076" rx="28" fill="#0F2238"/>
<rect width="1200" height="1076" rx="28" fill="url(#grid)"/>
<rect x="1" y="1" width="1198" height="1074" rx="27" fill="none" stroke="#3A5A80" stroke-width="2"/>
<g transform="translate(56,44)" fill="none" stroke="#F5B13D" stroke-width="5" stroke-linecap="round" stroke-linejoin="round"><rect x="-6" y="-6" width="76" height="76" rx="18" stroke="#3A5A80" stroke-width="2"/><path d="M12 18h9l7 26h24l6-18H24"/><circle cx="31" cy="53" r="3.5" fill="#F5B13D" stroke="none"/><circle cx="50" cy="53" r="3.5" fill="#F5B13D" stroke="none"/></g>
<text x="148" y="92" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="66" font-weight="800" fill="#EAF0F6" text-anchor="start" >ShopForge</text>
<text x="150" y="126" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="22" font-weight="400" fill="#93A9C2" text-anchor="start" >Backend API engineering with ASP.NET Core 10</text>
<rect x="1000" y="58" width="144" height="38" rx="19" fill="#14304D" stroke="#F26B5B" stroke-width="2"/>
<text x="1072.0" y="83" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="16" font-weight="600" fill="#EAF0F6" text-anchor="middle" >SQL Server</text>
<rect x="921" y="58" width="67" height="38" rx="19" fill="#14304D" stroke="#F5B13D" stroke-width="2"/>
<text x="954.5" y="83" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="16" font-weight="600" fill="#EAF0F6" text-anchor="middle" >JWT</text>
<rect x="798" y="58" width="111" height="38" rx="19" fill="#14304D" stroke="#5FD4B0" stroke-width="2"/>
<text x="853.5" y="83" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="16" font-weight="600" fill="#EAF0F6" text-anchor="middle" >EF Core</text>
<rect x="675" y="58" width="111" height="38" rx="19" fill="#14304D" stroke="#8B7CFF" stroke-width="2"/>
<text x="730.5" y="83" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="16" font-weight="600" fill="#EAF0F6" text-anchor="middle" >.NET 10</text>
<text x="56" y="178" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="31" font-weight="700" fill="#EAF0F6" text-anchor="start" >The client sends intent. The server decides the money.</text>
<line x1="56" y1="200" x2="1144" y2="200" stroke="#3A5A80" stroke-width="1.5"/>
<text x="56" y="240" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="22" font-weight="700" fill="#EAF0F6" text-anchor="start" >Every request takes the same road</text>
<line x1="115.0" y1="300.0" x2="1085.0" y2="300.0" stroke="#3A5A80" stroke-width="3"/>
<path d="M1085.0 332 V360 H115.0 V332" fill="none" stroke="#5FD4B0" stroke-width="2.5" stroke-dasharray="7 7" opacity="0.7"/>
<rect x="480.0" y="344" width="240" height="32" rx="8" fill="#0F2238"/>
<text x="600.0" y="366" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="600" fill="#5FD4B0" text-anchor="middle" >{ data, message, status }</text>
<rect x="56.0" y="268" width="118" height="64" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="115.0" y="296" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="middle" >React client</text>
<text x="115.0" y="317" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >:5173</text>
<rect x="56.0" y="268" width="118" height="64" rx="12" fill="none" stroke="#F5B13D" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.0010;0.0000;0.0611;1"/></rect>
<rect x="194.57142857142858" y="268" width="118" height="64" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="253.57142857142858" y="296" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="middle" >HTTPS</text>
<text x="253.57142857142858" y="317" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >redirect</text>
<rect x="194.57142857142858" y="268" width="118" height="64" rx="12" fill="none" stroke="#F5B13D" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.0553;0.0673;0.1284;1"/></rect>
<rect x="333.14285714285717" y="268" width="118" height="64" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="392.14285714285717" y="296" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="middle" >CORS</text>
<text x="392.14285714285717" y="317" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >Frontend</text>
<rect x="333.14285714285717" y="268" width="118" height="64" rx="12" fill="none" stroke="#F5B13D" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.1225;0.1345;0.1956;1"/></rect>
<rect x="471.7142857142858" y="268" width="118" height="64" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="530.7142857142858" y="296" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="middle" >JWT</text>
<text x="530.7142857142858" y="317" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >validate</text>
<rect x="471.7142857142858" y="268" width="118" height="64" rx="12" fill="none" stroke="#F26B5B" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.1898;0.2018;0.2629;1"/></rect>
<rect x="610.2857142857143" y="268" width="118" height="64" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="669.2857142857143" y="296" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Roles</text>
<text x="669.2857142857143" y="317" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >Admin gate</text>
<rect x="610.2857142857143" y="268" width="118" height="64" rx="12" fill="none" stroke="#F26B5B" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.2571;0.2691;0.3302;1"/></rect>
<rect x="748.8571428571429" y="268" width="118" height="64" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="807.8571428571429" y="296" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Controller</text>
<text x="807.8571428571429" y="317" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >stays thin</text>
<rect x="748.8571428571429" y="268" width="118" height="64" rx="12" fill="none" stroke="#F5B13D" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.3243;0.3363;0.3974;1"/></rect>
<rect x="887.4285714285716" y="268" width="118" height="64" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="946.4285714285716" y="296" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Service</text>
<text x="946.4285714285716" y="317" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >rules</text>
<rect x="887.4285714285716" y="268" width="118" height="64" rx="12" fill="none" stroke="#F5B13D" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.3916;0.4036;0.4647;1"/></rect>
<rect x="1026.0" y="268" width="118" height="64" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="1085.0" y="296" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="middle" >EF Core</text>
<text x="1085.0" y="317" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >SQL Server</text>
<rect x="1026.0" y="268" width="118" height="64" rx="12" fill="none" stroke="#F5B13D" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.4589;0.4709;0.5320;1"/></rect>
<text x="530.7142857142858" y="396" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#F26B5B" text-anchor="middle" >no token:</text>
<text x="530.7142857142858" y="415" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#F26B5B" text-anchor="middle" >401</text>
<text x="669.2857142857143" y="396" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#F26B5B" text-anchor="middle" >not Admin:</text>
<text x="669.2857142857143" y="415" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#F26B5B" text-anchor="middle" >403</text>
<text x="807.8571428571429" y="396" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#93A9C2" text-anchor="middle" >user id from</text>
<text x="807.8571428571429" y="415" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#93A9C2" text-anchor="middle" >the token</text>
<text x="946.4285714285716" y="396" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#93A9C2" text-anchor="middle" >one pricing</text>
<text x="946.4285714285716" y="415" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#93A9C2" text-anchor="middle" >rulebook</text>
<text x="1085.0" y="396" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#93A9C2" text-anchor="middle" >one</text>
<text x="1085.0" y="415" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#93A9C2" text-anchor="middle" >transaction</text>
<text x="115.0" y="396" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#93A9C2" text-anchor="middle" >intent only:</text>
<text x="115.0" y="415" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#93A9C2" text-anchor="middle" >ids + counts</text>
<circle r="9" fill="#F5B13D"><animate attributeName="fill" dur="9.0s" repeatCount="indefinite" values="#F5B13D;#F5B13D;#5FD4B0;#5FD4B0" keyTimes="0;0.4709;0.4909;1"/><animateMotion dur="9.0s" repeatCount="indefinite" path="M115.0 300.0 H1085.0 V360 H115.0 V300.0" calcMode="linear"/></circle>
<text x="56" y="468" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="22" font-weight="700" fill="#EAF0F6" text-anchor="start" >Checkout is one transaction</text>
<rect x="56" y="494" width="150" height="70" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="131.0" y="524" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="18" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Server cart</text>
<text x="131.0" y="547" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="middle" >ids, not prices</text>
<rect x="244" y="494" width="150" height="70" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="319.0" y="524" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="18" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Checks</text>
<text x="319.0" y="547" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="middle" >stock, coupon</text>
<rect x="432" y="494" width="150" height="70" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="507.0" y="524" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="18" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Pricing</text>
<text x="507.0" y="547" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="middle" >calculator</text>
<line x1="210" y1="529.0" x2="240" y2="529.0" stroke="#F5B13D" stroke-width="3" stroke-dasharray="7 7" marker-end="url(#arr)"><animate attributeName="stroke-dashoffset" from="14" to="0" dur="0.9s" repeatCount="indefinite"/></line>
<line x1="398" y1="529.0" x2="428" y2="529.0" stroke="#F5B13D" stroke-width="3" stroke-dasharray="7 7" marker-end="url(#arr)"><animate attributeName="stroke-dashoffset" from="14" to="0" dur="0.9s" repeatCount="indefinite"/></line>
<rect x="221.0" y="578" width="196" height="30" rx="15" fill="none" stroke="#F26B5B" stroke-width="2"/>
<text x="319.0" y="599" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="15" font-weight="400" fill="#F26B5B" text-anchor="middle" >fail: 400, no writes</text>
<line x1="507.0" y1="568" x2="507.0" y2="636" stroke="#F5B13D" stroke-width="3" stroke-dasharray="7 7" marker-end="url(#arr)"><animate attributeName="stroke-dashoffset" from="14" to="0" dur="0.9s" repeatCount="indefinite"/></line>
<rect x="56" y="640" width="644" height="108" rx="16" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<rect x="56" y="640" width="644" height="108" rx="16" fill="none" stroke="#5FD4B0" stroke-width="4" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.6436;0.6556;0.8333;1"/></rect>
<text x="78" y="672" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="700" fill="#EAF0F6" text-anchor="start" >SaveChangesAsync(): all three happen, or none do</text>
<rect x="78" y="690" width="227.6" height="40" rx="10" fill="#0F2238" stroke="#3A5A80" stroke-width="1.5"/>
<rect x="78" y="690" width="227.6" height="40" rx="10" fill="#5FD4B0" fill-opacity="0.22" stroke="#5FD4B0" stroke-width="2.5" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.4769;0.4889;0.7556;1"/></rect>
<text x="191.8" y="716" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="16" font-weight="600" fill="#EAF0F6" text-anchor="middle" >+ Order + snapshots</text>
<rect x="323.6" y="690" width="102.8" height="40" rx="10" fill="#0F2238" stroke="#3A5A80" stroke-width="1.5"/>
<rect x="323.6" y="690" width="102.8" height="40" rx="10" fill="#F5B13D" fill-opacity="0.22" stroke="#F5B13D" stroke-width="2.5" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.5324;0.5444;0.8111;1"/></rect>
<text x="375.0" y="716" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="16" font-weight="600" fill="#EAF0F6" text-anchor="middle" >− Stock</text>
<rect x="444.40000000000003" y="690" width="175.6" height="40" rx="10" fill="#0F2238" stroke="#3A5A80" stroke-width="1.5"/>
<rect x="444.40000000000003" y="690" width="175.6" height="40" rx="10" fill="#F26B5B" fill-opacity="0.22" stroke="#F26B5B" stroke-width="2.5" opacity="0"><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;0;0" keyTimes="0;0.5880;0.6000;0.8667;1"/></rect>
<text x="532.2" y="716" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="16" font-weight="600" fill="#EAF0F6" text-anchor="middle" >× Cart cleared</text>
<text x="760" y="468" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="22" font-weight="700" fill="#EAF0F6" text-anchor="start" >Pricing, decided on the server</text>
<polygon points="760,484 776,493 792,484 808,493 824,484 840,493 856,484 872,493 888,484 904,493 920,484 936,493 952,484 968,493 984,484 1000,493 1016,484 1032,493 1048,484 1064,493 1080,484 1096,493 1112,484 1128,493 1144,484 1144,760 1128,751 1112,760 1096,751 1080,760 1064,751 1048,760 1032,751 1016,760 1000,751 984,760 968,751 952,760 936,751 920,760 904,751 888,760 872,751 856,760 840,751 824,760 808,751 792,760 776,751 760,760" fill="#F1F3F2"/>
<text x="786" y="528" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="18" font-weight="800" fill="#10243A" text-anchor="start" >SHOPFORGE</text>
<text x="1118" y="528" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="18" font-weight="600" fill="#10243A" text-anchor="end" >SF-849204</text>
<line x1="786" y1="544" x2="1118" y2="544" stroke="#10243A" stroke-width="1.5" stroke-dasharray="6 5"/>
<g><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;1;0;0" keyTimes="0;0.0889;0.1189;0.9333;0.9733;1"/>
<text x="786" y="576" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="400" fill="#10243A" text-anchor="start" >Subtotal</text>
<text x="1118" y="576" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="600" fill="#10243A" text-anchor="end" >$200.00</text>
</g>
<g><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;1;0;0" keyTimes="0;0.1444;0.1744;0.9333;0.9733;1"/>
<text x="786" y="606" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="400" fill="#10243A" text-anchor="start" >SHOPFORGE25  −25%</text>
<text x="1118" y="606" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="600" fill="#10243A" text-anchor="end" >−$50.00</text>
</g>
<g><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;1;0;0" keyTimes="0;0.2000;0.2300;0.9333;0.9733;1"/>
<text x="786" y="636" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="400" fill="#10243A" text-anchor="start" >Express shipping</text>
<text x="1118" y="636" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="600" fill="#10243A" text-anchor="end" >+$18.00</text>
</g>
<g><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;1;0;0" keyTimes="0;0.2556;0.2856;0.9333;0.9733;1"/>
<text x="786" y="666" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="400" fill="#10243A" text-anchor="start" >Tax 8% of $150</text>
<text x="1118" y="666" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="17" font-weight="600" fill="#10243A" text-anchor="end" >+$12.00</text>
</g>
<line x1="786" y1="680" x2="1118" y2="680" stroke="#10243A" stroke-width="1.5" stroke-dasharray="6 5"/>
<g><animate attributeName="opacity" dur="9.0s" repeatCount="indefinite" values="0;0;1;1;0;0" keyTimes="0;0.3333;0.3633;0.9333;0.9733;1"/>
<rect x="968" y="692" width="150" height="46" rx="8" fill="#F5B13D"/>
<text x="786" y="726" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="30" font-weight="800" fill="#10243A" text-anchor="start" >TOTAL</text>
<text x="1108" y="728" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="30" font-weight="800" fill="#10243A" text-anchor="end" >$180.00</text>
</g>
<text x="56" y="810" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="22" font-weight="700" fill="#EAF0F6" text-anchor="start" >Defence in depth</text>
<rect x="56" y="830" width="204" height="60" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<circle cx="76" cy="860.0" r="6" fill="#5FD4B0"/>
<text x="94" y="856" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="start" >Signed tokens</text>
<text x="94" y="877" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="start" >HS256, 15 min</text>
<rect x="276" y="830" width="204" height="60" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<circle cx="296" cy="860.0" r="6" fill="#5FD4B0"/>
<text x="314" y="856" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="start" >Admin by SQL</text>
<text x="314" y="877" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="start" >no self-promotion</text>
<rect x="496" y="830" width="204" height="60" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<circle cx="516" cy="860.0" r="6" fill="#5FD4B0"/>
<text x="534" y="856" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="start" >Hashed passwords</text>
<text x="534" y="877" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="start" >Identity + rehash</text>
<rect x="56" y="904" width="204" height="60" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<circle cx="76" cy="934.0" r="6" fill="#5FD4B0"/>
<text x="94" y="930" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="start" >Id from the JWT</text>
<text x="94" y="951" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="start" >never the body</text>
<rect x="276" y="904" width="204" height="60" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<circle cx="296" cy="934.0" r="6" fill="#5FD4B0"/>
<text x="314" y="930" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="start" >Same 404</text>
<text x="314" y="951" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="start" >unknown or foreign</text>
<rect x="496" y="904" width="204" height="60" rx="12" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<circle cx="516" cy="934.0" r="6" fill="#5FD4B0"/>
<text x="534" y="930" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="start" >DTOs only</text>
<text x="534" y="951" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="start" >no mass assignment</text>
<text x="760" y="810" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="22" font-weight="700" fill="#EAF0F6" text-anchor="start" >Six tables, one deliberate gap</text>
<rect x="760" y="836" width="96" height="38" rx="10" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="808.0" y="861" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Users</text>
<rect x="900" y="836" width="84" height="38" rx="10" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="942.0" y="861" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Cart</text>
<rect x="1028" y="836" width="116" height="38" rx="10" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="1086.0" y="861" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Products</text>
<rect x="760" y="912" width="96" height="38" rx="10" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="808.0" y="937" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Orders</text>
<rect x="886" y="912" width="124" height="38" rx="10" fill="#14304D" stroke="#3A5A80" stroke-width="2"/>
<text x="948.0" y="937" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="middle" >OrderItems</text>
<rect x="1040" y="912" width="104" height="38" rx="10" fill="#14304D" stroke="#3A5A80" stroke-width="2" stroke-dasharray="6 5"/>
<text x="1092.0" y="937" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="16" font-weight="700" fill="#EAF0F6" text-anchor="middle" >Coupons</text>
<line x1="856" y1="855" x2="900" y2="855" stroke="#3A5A80" stroke-width="2.5"/>
<line x1="984" y1="855" x2="1028" y2="855" stroke="#3A5A80" stroke-width="2.5"/>
<line x1="808" y1="874" x2="808" y2="912" stroke="#3A5A80" stroke-width="2.5"/>
<line x1="856" y1="931" x2="886" y2="931" stroke="#3A5A80" stroke-width="2.5"/>
<path d="M980 912 L1060 874" stroke="#F5B13D" stroke-width="2.5" stroke-dasharray="6 6" fill="none"><animate attributeName="stroke-dashoffset" from="12" to="0" dur="1.1s" repeatCount="indefinite"/></path>
<text x="1144" y="902" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#F5B13D" text-anchor="end" >no FK</text>
<text x="760" y="974" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="14" font-weight="400" fill="#93A9C2" text-anchor="start" >Order lines copy name and price.</text>
<line x1="56" y1="990" x2="1144" y2="990" stroke="#3A5A80" stroke-width="1.5"/>
<text x="56" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="38" font-weight="800" fill="#F5B13D" text-anchor="start" >19</text>
<text x="114" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="400" fill="#EAF0F6" text-anchor="start" >endpoints</text>
<text x="262" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="38" font-weight="800" fill="#F5B13D" text-anchor="start" >5</text>
<text x="297" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="400" fill="#EAF0F6" text-anchor="start" >controllers</text>
<text x="470" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="38" font-weight="800" fill="#F5B13D" text-anchor="start" >6</text>
<text x="505" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="400" fill="#EAF0F6" text-anchor="start" >tables</text>
<text x="628" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="38" font-weight="800" fill="#F5B13D" text-anchor="start" >8</text>
<text x="663" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="400" fill="#EAF0F6" text-anchor="start" >migrations</text>
<text x="820" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="38" font-weight="800" fill="#F5B13D" text-anchor="start" >0</text>
<text x="855" y="1038" font-family="'Avenir Next','Segoe UI','Helvetica Neue',Helvetica,Arial,sans-serif" font-size="17" font-weight="400" fill="#EAF0F6" text-anchor="start" >prices trusted from the client</text>
<text x="600" y="1064" font-family="ui-monospace,'SF Mono',SFMono-Regular,Menlo,Consolas,'DejaVu Sans Mono',monospace" font-size="13" font-weight="400" fill="#93A9C2" text-anchor="middle" >github.com/CodeByZaigham/Backend-API-Engineering-ASP.NET-Core</text>
</svg>

---

# 🛒 ShopForge: Backend API Engineering with ASP.NET Core

### A layered e-commerce Web API built on .NET 10, EF Core and JWT. The server owns the prices.

*The client sends intent. The server decides the price, the stock check, the discount and the total.*

[![.NET](https://img.shields.io/badge/.NET-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![C#](https://img.shields.io/badge/C%23-ASP.NET%20Core-239120?style=for-the-badge&logo=csharp&logoColor=white)](https://learn.microsoft.com/aspnet/core)
[![EF Core](https://img.shields.io/badge/EF%20Core-10.0-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://learn.microsoft.com/ef/core/)
[![SQL Server](https://img.shields.io/badge/SQL%20Server-code--first-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
[![JWT](https://img.shields.io/badge/JWT-Bearer%20auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Swagger](https://img.shields.io/badge/Swagger-OpenAPI-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://swagger.io/)
[![REST](https://img.shields.io/badge/API-REST%20%2B%20JSON-0A66C2?style=for-the-badge)](#api-reference)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

---

## Overview

Many storefront backends quietly trust the browser: the cart total is calculated in JavaScript, the price arrives in the request body, and the server just stores whatever it is told. That is one edit in the dev tools away from a $0 order.

**ShopForge** is the backend for a React storefront, built the other way around. The client only says *which product*, *how many* and *which coupon*. Everything with money or stock attached is decided on the server, in one place, from the database.

It is a single ASP.NET Core 10 Web API organised into **API / Application / Domain / Infrastructure** layers, with JWT authentication, role-based authorisation, EF Core code-first migrations on SQL Server, and a server-side cart that turns into an order inside a single database transaction.

| Actor | What they can do |
|---|---|
| 🌐 **Visitor** | Browse and filter the catalogue, read one product, register, log in |
| 🙋 **Customer** (Bearer token) | Manage a server-side cart, validate coupons, place orders, read their own order history |
| 🛡️ **Admin** (Bearer token, `Admin` role) | Create, update and delete products, list every order, move an order through its status lifecycle |

> **Scope note.** This is a learning-focused, portfolio-grade backend. Payments are **not** processed: only the chosen payment *method* is recorded, and card details are never accepted or stored. The [Known Limitations](#known-limitations) section lists exactly what is and is not production-ready.

---

## Table of Contents

- [Highlights](#highlights)
- [Architecture](#architecture)
- [Checkout Flow](#checkout-flow)
- [Data Model](#data-model)
- [API Reference](#api-reference)
- [Pricing Rules](#pricing-rules)
- [Security Model](#security-model)
- [ASP.NET Core Concepts Demonstrated](#aspnet-core-concepts-demonstrated)
- [Design Decisions](#design-decisions)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [License](#license)

---

## Highlights

- **Server-authoritative pricing.** One `PricingCalculator` computes discount, shipping, tax and total. The cart endpoint and the checkout endpoint both call it, so the number a user sees in the cart is the number they are charged.
- **A cart that cannot go stale.** Cart rows store only `UserId`, `ProductId` and `Quantity`. The unit price is always read from `Product.Price`, so a price change is reflected immediately.
- **Atomic checkout.** Creating the order, decrementing stock and emptying the cart all happen in one `SaveChangesAsync()`, which is one database transaction. All three happen, or none do.
- **Order history that survives deletions.** Each `OrderItem` snapshots the product name, image and price at purchase time, and deliberately has no foreign key to `Products`, so deleting a product never rewrites the past.
- **Identity comes from the token, never the body.** The user id is read from the JWT claims on every protected endpoint, so one user cannot read or edit another user's cart or orders.
- **No ID probing.** Asking for someone else's order returns the same `404` as asking for one that does not exist.
- **Admins cannot be self-registered.** `RegisterUser` always assigns `Role.User`; the role is not part of the request model.
- **Self-upgrading password hashes.** Passwords are hashed with ASP.NET Core Identity's `PasswordHasher`. If the hasher reports `SuccessRehashNeeded` on login, the hash is transparently upgraded.
- **Flexible catalogue queries.** One endpoint supports category, free-text search, max price, offers-only and four sort orders, composed into a single SQL query with `IQueryable`.
- **Uniform response envelope.** Every endpoint returns `{ data, message, status }`, and the HTTP status code is chosen by the service layer through `response_model<T>.ToActionResult()`.
- **Enums as readable text,** in both JSON (`"express"`, `"Shipped"`) and the database (stored as strings), so rows are legible in SSMS.
- **Self-documenting.** Swagger UI with a Bearer authorize button and the built-in OpenAPI document are available in Development.

---

## Architecture

```mermaid
flowchart TD
    C(["React client<br/>localhost:5173"]) --> P

    subgraph P["Request pipeline (Program.cs order)"]
        direction LR
        P1["HTTPS redirection"] --> P2["CORS policy: Frontend"]
        P2 --> P3["JWT authentication"]
        P3 --> P4["Authorization<br/>Roles: Admin"]
    end

    P --> CT

    CT["<b>API layer</b><br/>authController · ProductsController · CartController<br/>CouponsController · OrdersController"]

    CT -->|"DTOs in, response_model out"| SV

    subgraph SV["Application layer"]
        direction LR
        S1["authservice"]
        S2["ProductsService"]
        S3["CartService"]
        S4["CouponService"]
        S5["OrderService"]
        PC["PricingCalculator<br/>static, single source of truth"]
    end

    S3 --> PC
    S5 --> PC
    S3 --> S4
    S5 --> S4

    SV --> DB["Infrastructure<br/>appdbcontext + migrations"]
    DB --> SQL[("SQL Server")]
```

**Reading the diagram.**

1. A request passes through the pipeline in the order declared in `Program.cs`. CORS is placed **before** authentication so that browser pre-flight requests are answered correctly.
2. Controllers stay thin: they pull the user id from the token, call one service method and return `result.ToActionResult()`.
3. Services hold the business rules and talk to EF Core through `appdbcontext`. Every service is registered as `Scoped` and consumed through an interface (`iCartService`, `iOrderService`, ...).
4. `CartService` and `OrderService` both depend on `CouponService` for coupon lookup and on `PricingCalculator` for every number, so the two cannot drift apart.
5. Domain entities live in `Domain/models`, and DTOs in `Application/DTO` keep persistence shapes out of the API surface (no password hash ever leaves the server).

### The response envelope

```csharp
// generics/response_model.cs: one shape for every endpoint
public class response_model<T>
{
    public T? Data { get; set; }
    public string? Message { get; set; }
    public bool Status { get; set; }

    [JsonIgnore] public int HttpCode { get; set; } = 200;   // picks the HTTP status, never sent to the client

    public static response_model<T> success(T? data, string message) { ... }
    public static response_model<T> fail(T? data, string message, int httpCode = 400) { ... }

    public IActionResult ToActionResult() => new ObjectResult(this) { StatusCode = HttpCode };
}
```

```json
{ "data": { "...": "..." }, "message": "cart loaded", "status": true }
```

### Reading the user id from the token

```csharp
// generics/UserClaimsExtensions.cs
public static Guid? GetUserId(this ClaimsPrincipal user)
{
    var value = user.FindFirst(ClaimTypes.NameIdentifier)?.Value
             ?? user.FindFirst("nameid")?.Value
             ?? user.FindFirst("sub")?.Value;

    return Guid.TryParse(value, out var id) ? id : null;
}
```

---

## Checkout Flow

`POST /api/orders` takes the contact and shipping details, and converts the **server-side cart** into an order. The request never contains items or prices.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant OC as OrdersController
    participant OS as OrderService
    participant CS as CouponService
    participant PC as PricingCalculator
    participant DB as SQL Server

    C->>OC: POST /api/orders (address, shipping, payment, coupon?)
    OC->>OC: read userId from JWT
    OC->>OS: PlaceOrder(userId, dto)
    OS->>DB: load cart rows + products (tracked)
    alt cart empty
        OS-->>C: 400 "Your cart is empty."
    end
    OS->>OS: every product available and quantity <= stock?
    alt a check fails
        OS-->>C: 400 "<product>: only N left in stock."
    end
    opt coupon supplied
        OS->>CS: FindValidCoupon(code)
        CS-->>OS: coupon or null
        Note over OS: null means 400 "Invalid or expired coupon code."
    end
    OS->>PC: Calculate(subtotal, discount %, shipping method)
    PC-->>OS: subtotal, discount, shipping, tax, total
    OS->>OS: build Order + OrderItem snapshots, decrement stock, remove cart rows
    OS->>DB: SaveChangesAsync (one transaction)
    OS-->>C: 200 order with human-readable number, e.g. SF-849204
```

The heart of it is a single unit of work:

```csharp
// Application/services/OrderService.cs
foreach (var row in cartRows)
    row.Product!.StockQuantity -= row.Quantity;

_context.Orders.Add(order);
_context.Cart.RemoveRange(cartRows);

// One SaveChanges = one database transaction: order + stock + cart clear
// either all happen or none happen.
await _context.SaveChangesAsync();
```

---

## Data Model

```mermaid
erDiagram
    USERS ||--o{ CART : "owns"
    PRODUCTS ||--o{ CART : "appears in"
    USERS ||--o{ ORDERS : "places"
    ORDERS ||--|{ ORDERITEMS : "contains"
    PRODUCTS ||..o{ ORDERITEMS : "snapshot only, no FK"

    USERS {
        guid Id PK
        string Name
        string Email
        string Password "hashed"
        string Phone
        string Gender
        string Role "Admin or User"
    }
    PRODUCTS {
        guid Id PK
        string Name
        string Image1 "Image2 and Image3 optional"
        decimal Price
        string Category
        int StockQuantity
        bool IsAvailable
        decimal Rating "0 to 5"
        bool IsOffer
    }
    CART {
        guid Id PK
        guid UserId FK
        guid ProductId FK
        int Quantity "1 to 100"
    }
    ORDERS {
        guid Id PK
        string OrderNumber UK "SF-849204"
        guid UserId FK
        string Status
        string ShippingMethod
        string PaymentMethod
        decimal Subtotal
        decimal Discount
        decimal ShippingCost
        decimal Tax
        decimal Total
        string CouponCode
    }
    ORDERITEMS {
        guid Id PK
        guid OrderId FK
        guid ProductId "plain column, not a FK"
        string ProductName "snapshot"
        decimal UnitPrice "snapshot"
        int Quantity
    }
    COUPONS {
        guid Id PK
        string Code UK "UPPER CASE"
        int DiscountPercent "1 to 100"
        bool IsActive
        datetime ExpiresAt
    }
```

| Constraint | Why it exists |
|---|---|
| Unique index on `Cart (UserId, ProductId)` | One row per product per user. Adding the same product again increases the quantity instead of creating a duplicate row |
| Unique index on `Orders.OrderNumber` | Human-readable order numbers must be unambiguous |
| Unique index on `Coupons.Code` | Coupon lookup is by code |
| `Orders → Users` uses `DeleteBehavior.Restrict` | A user's order history cannot be wiped by deleting the user |
| `Cart → Users` / `Cart → Products` cascade | Deleting a user or product cleans up carts automatically |
| Money columns are `decimal(18,2)`, rating is `decimal(3,1)` | Exact decimal arithmetic, never floating point |
| `Role`, `Status`, `ShippingMethod`, `PaymentMethod` stored as strings | Readable rows and safe against enum re-ordering |

Two coupons are seeded by the migrations: `SHOPFORGE25` (25 %) and `SHOPFORGE40` (40 %).

---

## API Reference

Base URL in development: `http://localhost:5211`. Interactive docs: `/swagger`.

**Auth column:** 🌐 public · 🔑 any logged-in user · 🛡️ `Admin` role.

### Authentication

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/auth/RegisterUser` | 🌐 | Create an account. Body: `firstName`, `lastName?`, `email`, `password` (min 6), `confirmPassword`, `phone?`, `gender?` |
| `POST` | `/api/auth/Login` | 🌐 | Returns a JWT. Unknown email and wrong password give the same `401` message |
| `GET` | `/api/auth/me` | 🔑 | Profile of the current user (never includes the password hash) |

### Products

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `GET` | `/api/Products/GetProducts` | 🌐 | List with filters (below) |
| `GET` | `/api/Products/{id}` | 🌐 | One product, `404` if missing |
| `POST` | `/api/Products/AddProduct` | 🛡️ | Create a product. If the same **name + category** already exists, the stock is added to it instead |
| `PATCH` | `/api/Products/UpdateProduct` | 🛡️ | Partial update: blank text fields and non-positive price/rating leave the existing value untouched |
| `DELETE` | `/api/Products/DeleteProduct?ProductId={id}` | 🛡️ | Delete a product |

`GetProducts` query parameters:

| Parameter | Values | Behaviour |
|---|---|---|
| `category` | `all` · `offers` · any category name (case-insensitive) | `all` or empty means no filter, `offers` returns discounted items |
| `search` | free text | Matches name, description and category |
| `maxPrice` | decimal | Price ceiling |
| `isOffer` | `true` | Offers only |
| `sort` | `featured` (default) · `price-low` · `price-high` · `rating` | `featured` is oldest first, then by name |

```http
GET /api/Products/GetProducts?category=shoes&search=leather&maxPrice=150&sort=price-low
```

### Cart (all routes 🔑, scoped to the token's user)

| Method | Route | Purpose |
|---|---|---|
| `GET` | `/api/cart?couponCode=&shippingMethod=` | Items plus every computed number: subtotal, discount, shipping, tax, total |
| `POST` | `/api/cart/items` | Add `{ productId, quantity }`. Quantities merge, stock is enforced |
| `PUT` | `/api/cart/items/{productId}` | Set the quantity (1 to 100, capped by stock) |
| `DELETE` | `/api/cart/items/{productId}` | Remove one product |
| `DELETE` | `/api/cart` | Empty the cart |

### Coupons

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/coupons/validate` | 🔑 | `{ "code": "SHOPFORGE25" }` returns the percentage if the code exists, is active and has not expired. Codes are trimmed and upper-cased |

### Orders

| Method | Route | Auth | Purpose |
|---|---|---|---|
| `POST` | `/api/orders` | 🔑 | Convert the cart into an order ([flow above](#checkout-flow)) |
| `GET` | `/api/orders` | 🔑 | My orders, newest first |
| `GET` | `/api/orders/{id}` | 🔑 | One order. Admins can open any order, customers only their own |
| `GET` | `/api/orders/all` | 🛡️ | Every order, newest first |
| `PATCH` | `/api/orders/{id}/status` | 🛡️ | `{ "status": "Shipped" }` |

Order status lifecycle values: `Pending` → `Confirmed` → `Shipped` → `Delivered`, or `Cancelled`.
Shipping methods: `standard` · `express`. Payment methods: `card` · `paypal` · `cod`. Enum values are written as text and read case-insensitively.

---

## Pricing Rules

Every price in the system comes from one static class, used by both the cart and the checkout:

```csharp
// Application/services/PricingCalculator.cs
public const decimal TaxRate = 0.08m;
public const decimal StandardShippingCost = 0m;
public const decimal ExpressShippingCost = 18m;

public static PriceBreakdown Calculate(decimal subtotal, int discountPercent, ShippingMethod method)
{
    var discount = Math.Round(subtotal * discountPercent / 100m, 2);
    var shipping = subtotal <= 0 ? 0m : method == ShippingMethod.Express ? ExpressShippingCost : StandardShippingCost;
    var tax      = Math.Round((subtotal - discount) * TaxRate, 2);
    var total    = subtotal - discount + shipping + tax;

    return new PriceBreakdown(subtotal, discount, shipping, tax, total);
}
```

| Step | Rule | Example: $200 cart, `SHOPFORGE25`, express |
|---|---|---|
| Subtotal | Sum of `Product.Price × Quantity` from the database | $200.00 |
| Discount | `subtotal × percent / 100`, rounded to 2 decimals | −$50.00 |
| Shipping | Standard is free, express is $18, empty cart is $0 | +$18.00 |
| Tax | 8 % of the **discounted** subtotal (shipping is not taxed) | +$12.00 |
| **Total** | `subtotal − discount + shipping + tax` | **$180.00** |

---

## Security Model

| Concern | How it is handled |
|---|---|
| **Authentication** | JWT Bearer, HS256, validated for issuer, audience, lifetime and signing key. Default lifetime 15 minutes |
| **Authorisation** | `[Authorize]` on the cart, coupon and order controllers. `[Authorize(Roles = "Admin")]` on product writes and order administration |
| **Password storage** | `PasswordHasher` from ASP.NET Core Identity (salted, iterated), with automatic rehash on login when the algorithm is upgraded |
| **Privilege escalation** | The registration model has no role field, and the service hard-codes `Role.User` |
| **Broken object-level authorisation** | The user id is taken from the validated token. Cart and order queries are filtered by it. Foreign order ids return `404`, not `403` |
| **User enumeration on login** | Unknown email and wrong password return the identical message and status |
| **Mass assignment** | Requests bind to dedicated DTOs (`registerdto`, `placeorderdto`, ...), never directly to EF entities |
| **Input validation** | `DataAnnotations` on every DTO (`[Required]`, `[EmailAddress]`, `[Range]`, `[MinLength]`, `[Compare]`), enforced automatically by `[ApiController]` |
| **Secrets** | JWT signing key and connection string are read from configuration and kept in **user-secrets** in development, not in source control |
| **Payment data** | Only the payment *method* is stored. Card numbers are never accepted |
| **Browser access** | A named CORS policy allows only the configured front-end origin |

---

## ASP.NET Core Concepts Demonstrated

| Concept | Where to find it |
|---|---|
| Layered structure: API, Application, Domain, Infrastructure | folder layout, `Program.cs` |
| **Dependency injection** with scoped services, interface-per-service and **primary constructors** | `Program.cs`, `Application/services/*.cs` |
| **JWT Bearer authentication** (issue and validate) | `Program.cs`, `Application/services/authservice.cs` |
| **Role-based authorisation** with `[Authorize(Roles = "Admin")]` | `ProductsController`, `OrdersController` |
| Middleware ordering (HTTPS → CORS → AuthN → AuthZ) | `Program.cs` |
| Named **CORS policy** | `Program.cs` |
| **EF Core code-first migrations** and fluent configuration | `Infrastructure/config/appdbcontext.cs`, `Infrastructure/Migrations/` |
| **Seed data** with `HasData` | `appdbcontext.cs` (coupons) |
| **Value conversions** (enum → string) and `[Precision]` | `appdbcontext.cs`, `Domain/models/Order.cs` |
| Composite and unique indexes, delete behaviours | `appdbcontext.cs` |
| `IQueryable` composition, `AsNoTracking`, projection to DTOs | `ProductsService.Getallproducts` |
| **Unit of work** through a single `SaveChangesAsync` | `OrderService.PlaceOrder` |
| Generic **result envelope** with `IActionResult` conversion | `generics/response_model.cs` |
| `ClaimsPrincipal` **extension method** | `generics/UserClaimsExtensions.cs` |
| Route constraints (`{id:guid}`) that keep `/orders/all` and `/orders/{id}` unambiguous | `OrdersController` |
| Model binding from route, query and body with `[FromQuery]` / `[FromBody]` | `CartController` |
| Enum serialisation with `JsonStringEnumConverter` | `Program.cs` |
| **Swagger UI** with a Bearer security scheme, plus built-in OpenAPI | `Program.cs` |

---

## Design Decisions

| Decision | Reasoning |
|---|---|
| **The cart lives on the server** | The client cannot invent items or prices, and the cart follows the user across devices |
| **No `UnitPrice` on cart rows** | The price is always read from `Product.Price`, so a cart can never show or charge a stale price |
| **One `PricingCalculator` for cart and order** | A pricing rule changes in exactly one place. What the cart shows is what checkout charges |
| **Snapshot data on `OrderItem`, with no FK to `Products`** | Historical orders must stay correct even after a product is renamed, re-priced or deleted |
| **`Restrict` on `Orders → Users`** | Financial history is not silently cascaded away |
| **Identity from claims, not request bodies** | Removes a whole class of "edit someone else's data" bugs |
| **Same `404` for "missing" and "not yours"** | Prevents attackers from discovering which order ids exist |
| **`AddProduct` merges stock for an existing name + category** | Restocking and creating share one admin action. Detail edits go through `UpdateProduct` |
| **`UpdateProduct` is a partial update** | Blank text fields and non-positive price or rating keep their current value, so a small PATCH cannot wipe data |
| **Status code chosen by the service, sent by one method** | `response_model<T>.ToActionResult()` keeps controllers to a few lines and makes failures consistent |
| **Enums as strings in JSON and SQL** | Readable payloads, readable rows, and no breakage if the enum order changes |
| **Order numbers such as `SF-849204`** | Customers can quote them. Collisions are checked (5 attempts) before falling back to a GUID-based suffix |
| **Coupons in the database, not in the client** | Codes can be deactivated or expire without redeploying the front end |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime and framework | **.NET 10**, **ASP.NET Core** Web API (controllers) |
| Language | **C#** with nullable reference types and implicit usings enabled |
| Data access | **Entity Framework Core 10** (`Microsoft.EntityFrameworkCore.SqlServer`, `.Tools`), code-first migrations |
| Database | **Microsoft SQL Server** |
| Authentication | `Microsoft.AspNetCore.Authentication.JwtBearer` 10.0.4 |
| Password hashing | `PasswordHasher<T>` from ASP.NET Core Identity |
| API docs | **Swashbuckle.AspNetCore** 10.3.0 (Swagger UI) and `Microsoft.AspNetCore.OpenApi` |
| Configuration | `appsettings.json`, **user-secrets**, environment variables |
| Intended client | A React (Vite) storefront on `http://localhost:5173` |

---

## Project Structure

```
Backend-API-Engineering-ASP.NET-Core/
├── API/
│   └── controllers/
│       ├── authController.cs         # register, login, current user
│       ├── ProductsController.cs     # catalogue + admin product management
│       ├── CartController.cs         # server-side cart
│       ├── CouponsController.cs      # coupon validation
│       └── OrdersController.cs       # checkout, history, admin order management
│
├── Application/
│   ├── DTO/                          # request and response contracts
│   ├── iservices/                    # service interfaces
│   └── services/
│       ├── authservice.cs            # hashing, JWT issuing
│       ├── ProductsService.cs        # filtering, sorting, upsert
│       ├── CartService.cs            # cart rules and summary
│       ├── CouponService.cs          # validity checks
│       ├── OrderService.cs           # checkout transaction
│       └── PricingCalculator.cs      # the single pricing rulebook
│
├── Domain/
│   └── models/                       # Users, Product, CartItem, Coupon, Order, OrderItem
│
├── Infrastructure/
│   ├── config/appdbcontext.cs        # DbContext, indexes, conversions, seed data
│   └── Migrations/                   # InitialCreate → Products → cart → images → orders → coupons
│
├── generics/
│   ├── response_model.cs             # { data, message, status } envelope
│   └── UserClaimsExtensions.cs       # GetUserId() from the JWT
│
├── Properties/launchSettings.json    # dev URLs
├── Program.cs                        # DI, auth, CORS, Swagger, pipeline
├── appsettings.json                  # non-secret settings (JWT issuer/audience/lifetime)
├── shopforge backend.csproj
└── README.md
```

---

## Getting Started

### Prerequisites

- [.NET SDK 10](https://dotnet.microsoft.com/download)
- A SQL Server instance: LocalDB, SQL Server Express, or Docker (below)
- The EF Core CLI: `dotnet tool install --global dotnet-ef`

### 1 · Clone and restore

```bash
git clone https://github.com/CodeByZaigham/Backend-API-Engineering-ASP.NET-Core.git
cd Backend-API-Engineering-ASP.NET-Core

dotnet restore
```

> Run the remaining commands from the folder that contains `shopforge backend.csproj`.

### 2 · Start SQL Server (skip if you already have one)

```bash
docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong!Passw0rd" \
  -p 1433:1433 --name shopforge-sql -d mcr.microsoft.com/mssql/server:2022-latest
```

### 3 · Add your secrets

The connection string and the JWT signing key are **not** in the repository. Store them with user-secrets:

```bash
dotnet user-secrets set "ConnectionStrings:Default" "Server=localhost,1433;Database=ShopForge;User Id=sa;Password=YourStrong!Passw0rd;TrustServerCertificate=True"

# any random string of 32+ characters, e.g. the output of: openssl rand -base64 48
dotnet user-secrets set "JWT:Key" "<your-long-random-signing-key>"
```

The app **will not start** without `JWT:Key`. If your clone has no `appsettings.json` (it is listed in `.gitignore`), create one next to `Program.cs`:

```json
{
  "Logging": { "LogLevel": { "Default": "Information", "Microsoft.AspNetCore": "Warning" } },
  "AllowedHosts": "*",
  "JWT": {
    "Issuer": "shopforge-client",
    "Audience": "shopforge-backend",
    "AccessTokenMinutes": "15"
  }
}
```

### 4 · Create the database

```bash
dotnet ef database update
```

This applies every migration and seeds the two coupon codes.

### 5 · Run

```bash
dotnet watch run
```

| URL | What |
|---|---|
| `http://localhost:5211/` | Health message: `API is working successfully!` |
| `http://localhost:5211/swagger` | Swagger UI (Development only) |
| `http://localhost:5211/openapi/v1.json` | OpenAPI document (Development only) |
| `https://localhost:7280` | HTTPS profile |

### 6 · Try it end to end

**Register and log in**

```bash
curl -X POST http://localhost:5211/api/auth/RegisterUser \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Ada","lastName":"Lovelace","email":"ada@example.com","password":"secret1","confirmPassword":"secret1"}'

curl -X POST http://localhost:5211/api/auth/Login \
  -H "Content-Type: application/json" \
  -d '{"email":"ada@example.com","password":"secret1"}'
# → { "data": { "token": "<JWT>", "message": "login successful" }, "message": "login successful", "status": true }
```

**Create an admin.** Nobody can register as an admin, so promote your account in the database once, then log in again to get a token that carries the new role:

```sql
UPDATE Users SET Role = 'Admin' WHERE Email = 'ada@example.com';
```

**Add a product (admin token)**

```bash
curl -X POST http://localhost:5211/api/Products/AddProduct \
  -H "Authorization: Bearer <ADMIN_JWT>" -H "Content-Type: application/json" \
  -d '{"name":"Leather Boots","image1":"https://example.com/boots.jpg","price":120,"category":"shoes","stockQuantity":25,"rating":4.5,"isOffer":false,"isAvailable":true}'
```

**Shop: add to cart, price it, check out (customer token)**

```bash
curl -X POST http://localhost:5211/api/cart/items \
  -H "Authorization: Bearer <JWT>" -H "Content-Type: application/json" \
  -d '{"productId":"<PRODUCT_ID>","quantity":2}'

curl "http://localhost:5211/api/cart?couponCode=SHOPFORGE25&shippingMethod=express" \
  -H "Authorization: Bearer <JWT>"

curl -X POST http://localhost:5211/api/orders \
  -H "Authorization: Bearer <JWT>" -H "Content-Type: application/json" \
  -d '{"email":"ada@example.com","phone":"+10000000","firstName":"Ada","lastName":"Lovelace","address":"1 Analytical St","city":"London","state":"LDN","postalCode":"N1","shippingMethod":"express","paymentMethod":"cod","couponCode":"SHOPFORGE25"}'
```

**Using Swagger instead:** open `/swagger`, click **Authorize**, and paste the token (the `Bearer ` prefix is added for you).

---

## Configuration

| Setting | Where | Value |
|---|---|---|
| Database connection | `ConnectionStrings:Default` (user-secrets) | Your SQL Server connection string |
| JWT signing key | `JWT:Key` (user-secrets) | **Required**, 32+ random characters |
| JWT issuer / audience | `appsettings.json` | `shopforge-client` / `shopforge-backend` |
| Access-token lifetime | `JWT:AccessTokenMinutes` | `15` (also the in-code default) |
| Allowed front-end origin | `Program.cs` → CORS policy `Frontend` | `http://localhost:5173` |
| Tax rate | `PricingCalculator.TaxRate` | `8 %` |
| Shipping | `PricingCalculator` | Standard `$0`, Express `$18` |
| Seeded coupons | `appdbcontext.cs` | `SHOPFORGE25` (25 %), `SHOPFORGE40` (40 %) |
| Cart quantity per line | `CartItem` / DTOs | 1 to 100 |
| Minimum password length | `registerdto` | 6 |
| Dev URLs | `Properties/launchSettings.json` | `http://localhost:5211`, `https://localhost:7280` |

---

## Known Limitations

Listed openly, because knowing where a project stops is part of understanding it.

- **No automated tests yet.** Behaviour is verified manually through Swagger and HTTP requests.
- **No payment processing.** The payment method is recorded and nothing is charged.
- **Stock is not concurrency-safe.** There is no row version or lock, so two simultaneous checkouts for the last unit could both pass the stock check.
- **Duplicate emails are prevented in code only.** `Users.Email` has no unique database index, so two simultaneous registrations could race.
- **No refresh tokens or revocation.** Access tokens last 15 minutes and there is no logout endpoint. A changed role takes effect only after the next login.
- **Order status has no transition rules.** An admin can set any status from any status, and cancelling an order does **not** return stock.
- **No pagination** on products or orders. Both return full lists.
- **Two result styles coexist.** Cart, coupon and order services return `response_model<T>`, while the auth and product services return `Tuple<int, ...>` codes that the controllers translate.
- **Validation errors use the framework's default format,** not the `{ data, message, status }` envelope, and every successful response is `200` (no `201` or `204`).
- **Product routes are verb-style** (`GetProducts`, `AddProduct`) while the rest of the API is resource-style.
- **Admin bootstrap is manual** (one SQL statement, shown above).
- **Product images are URL strings.** There is no upload or storage endpoint.
- **Development-oriented defaults:** the CORS origin is hard-coded, and JWT metadata validation does not require HTTPS (`RequireHttpsMetadata = false`).
- **No global exception handler, rate limiting, caching or structured logging yet.**

---

## Roadmap

- [ ] **Test suite:** xUnit unit tests for `PricingCalculator`, `CouponService` and the checkout rules, plus integration tests with `WebApplicationFactory`
- [ ] **Concurrency-safe stock** with an EF `RowVersion` token or a conditional `UPDATE`
- [ ] **Unique index on `Users.Email`** and a graceful duplicate-key response
- [ ] **Order state machine** with legal transitions, and restock on cancellation
- [ ] **Pagination and sorting** for products and orders
- [ ] **Unify results:** one `response_model<T>` everywhere, a global exception handler and `ProblemDetails`-shaped validation errors in the same envelope
- [ ] **Refresh tokens** and token revocation
- [ ] **Rate limiting** on login and registration with the built-in rate limiter middleware
- [ ] **Response caching** for the catalogue endpoints
- [ ] **Resource-style product routes** (`GET /api/products`, `POST /api/products`) and API versioning
- [ ] **Payment integration** (for example Stripe) behind an `IPaymentService`
- [ ] **Docker Compose** with the API and SQL Server together, plus **health checks**
- [ ] **CI pipeline** on GitHub Actions: restore, build, test
- [ ] **Structured logging** with Serilog

---

## License

Released under the [MIT License](LICENSE).

---

<div align="center">

**Built by [CodeByZaigham](https://github.com/CodeByZaigham)**

*If this helped you understand backend API design in ASP.NET Core, a ⭐ is much appreciated.*

</div>