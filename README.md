# SecureCRT-Highlight-Config-Cisco

	<key name="Keywords">
		<key name="Cisco">
			<array name="Keyword List V3">
				<string>&quot;(?i)up&quot;,0038c355,0000001d,0000001f</string>
				<string>&quot;(?i)down&quot;,000000ff,00000001,00000001</string>
				<string>&quot;[^&gt;]+&gt;&quot;,00ff9600,00000005,00000017</string>
				<string>&quot;[^#]+#&quot;,00ff9600,0000000d,0000001f</string>
				<string>&quot;\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}&quot;,00c3b640,0000000d,0000000f</string>
				<string>&quot;(?i)enabled&quot;,0038c355,00000011,00000011</string>
				<string>&quot;(?i)disabled&quot;,000000ff,00000011,00000011</string>
				<string>&quot;(?i)\bvlan*\b&quot;,00ff83d7,00000001,00000001</string>
			</array>
			<dword name="Match Case">1</dword>
			<dword name="Regex Line Mode">0</dword>
			<string name="List Name">Cisco</string>
		</key>
		<key name="kont">
			<array name="Keyword List V3">
				<string>&quot;up&quot;,000096a1,00000000,00000003</string>
				<string>&quot;down&quot;,000000ff,00000000,00000001</string>
			</array>
			<dword name="Match Case">0</dword>
			<dword name="Regex Line Mode">1</dword>
			<string name="List Name">kont</string>
		</key>
	</key>
	<key name="ButtonBarV5">
		<array name="Default">
			<string>SEND,do ,do,,,0,0,,</string>
			<string>SEND,sh ip int br\\r,sh ip,,,0,3,,</string>
			<string>SEND,conf t\\r,conf t,,,0,4,,</string>
			<string>SEND,end\\r,end,,,0,5,,</string>
			<string>SEND,exit\\r,exit,,,0,8,,</string>
			<string>MENU_TOGGLE_KEYWORD_HIGHLIGHTING,,KW on/of,,,0,7,,</string>
		</array>
	</key>
