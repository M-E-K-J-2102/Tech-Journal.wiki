**Deliverable 1**: 

<img width="592" height="260" alt="{E7D66F50-1C4B-47A0-88FE-C22E54C2CD8B}" src="https://github.com/user-attachments/assets/98befea6-5e08-483e-85b6-f502440dfdd6" />

**Deliverable 2**: 

<img width="616" height="330" alt="{CB022AE6-E1CF-4BE1-B2A4-807BE79C9D9B}" src="https://github.com/user-attachments/assets/499b3bf9-b488-4c31-9bd3-d9f245f0b605" />


<img width="999" height="796" alt="{25062CD0-F30B-4627-8E71-6BF2998F9A0F}" src="https://github.com/user-attachments/assets/8e14e49a-60d7-46d3-bfe1-9c4f41d2b894" />

**Deliverable 3**: 

<img width="490" height="209" alt="{78D65AB0-47EE-40AF-A3CF-29ACD05E646D}" src="https://github.com/user-attachments/assets/90a4f40e-dd2f-4908-b9d3-0fdab2b45f04" />

<img width="440" height="170" alt="{7D9F4F0C-9E87-4EFA-9AE7-383B657E6D77}" src="https://github.com/user-attachments/assets/b336ed17-544e-44fc-b73e-cd861255f529" />

**Deliverable 4 & 5**: 

<img width="622" height="470" alt="{E7A86EB5-55DE-4689-9906-72E1F31D60D0}" src="https://github.com/user-attachments/assets/037b02c5-99ed-44ac-9f44-23c8190a2f6b" />


<img width="1073" height="400" alt="{877315E5-A547-4380-81DB-948951D41EBF}" src="https://github.com/user-attachments/assets/54c1e8ce-03af-4796-8817-b2e9582a0c7b" />

<img width="469" height="199" alt="{41819C1F-41EA-4278-A13D-4F4F5A758F10}" src="https://github.com/user-attachments/assets/c4883dbe-621d-4a8b-988d-1f38f23808c7" />

**Deliverable 6**: 

<img width="862" height="462" alt="{38F482E8-DC8B-46F2-B670-8EA4954D0373}" src="https://github.com/user-attachments/assets/86fc8fc8-c126-4bd9-8809-3f7fc0ab7be0" />

**What time did the VPN tunnel come up? Find the line that shows that the interface was assigned the tunnel IP.**

Search for the phrase “Initialization Sequence Completed”. What does this show about the tunnel state?
Find the bytes sent and received when the client and server pinged each other.

we had an absence of logs while doing the VPN lab. we believe it could have been a misconfiguration when installing openVPN. this can be extremely problematic as not having logs can let attackers getting away with entering and exiting systems essentially without a trace. additionaly, if an insider threat is reported, we would not be able to go back and see what employees have been doing while logged in or what information they have been accessing essentially preventing us from knowing what is even going on within our very systems we are trying to protect.
**Deliverable 7:**
`route print`
 
<img width="698" height="660" alt="image" src="https://github.com/user-attachments/assets/3d830def-bfa6-4911-bac2-4418f905fad6" />

* this shows all of the active routes for IPv4 and 6 and also shows other important info like what gateways and interfaces to use.

`ipconfig /all`

<img width="699" height="820" alt="image" src="https://github.com/user-attachments/assets/d4292c7d-2a37-4ffa-b793-e51d873684da" />

* this command shows all interfaces, MACs, and adapter info. used extremely often because of its practicality and usefulness when debugging.

`-an`

<img width="326" height="399" alt="image" src="https://github.com/user-attachments/assets/8411ef3a-67c1-42c4-a1b2-e61c77170c62" />

* Shows open ports on TCP and UDP as well as whether they are listening or established or something else. this command also shows what addresses are connected

`netstat -b`

<img width="328" height="230" alt="image" src="https://github.com/user-attachments/assets/8c391533-17e3-4c0e-af1e-fc4fa1f688fd" />

* this command shows connection info, including the different services related to open ports, as well as the connected addresses and established states. 

`eventvwr.msc → Application`
(same screenshot as above)
* There was no any events related to OpenVPN, although it can still be useful to diagnose issues related to applications, or any other windows and security issues

`WF → Monitoring → Logging`

<img width="574" height="415" alt="image" src="https://github.com/user-attachments/assets/785b3835-560c-41a2-8caf-989022eb346a" />

* logs were not enabled so there are no logs to show. we had this issue earlier on too. 

**Deliverable 8:** If we used asymmetric encryption for this same process, it would make the key exchange easier and more secure. However, encrypting all traffic asymmetrically would be much slower and require more processing power to the point where it might be impractical for the average vpn user. this is why vpns use a hybrid approach since it is able to balance asymmetric encryption to exchange a symmetric session key, and symmetric encryption for the actual data transfer.