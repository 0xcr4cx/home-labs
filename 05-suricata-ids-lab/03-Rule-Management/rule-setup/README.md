## Rules

#### 1. Default rule directory
All Suricata rules are stored in the following directory.

`/etc/suricata/rules/`
to list all the available rules use `ls`.
<img width="866" height="629" alt="image" src="screenshot-01.png" />

#### 2. Rule view 
To view the specific rule use 

`sudo less _.rules`

example: `sudo less http2-events.rules `

#### 3. Rule configuration
Suricata is instructed which rules to load via the configuration file
`sudo nano /etc/suricata/suricata.yaml`

##### vars 
Locate the section called **vars**.
<img width="866" height="629" alt="image" src="screenshot-02.png" />
As I have put my ubantu server ip - 192.168.1.4, you can put yours here.


##### af-packet
verify your network network interface using `ifconfig`
<img width="866" height="629" alt="image" src="screenshot-03.png" />

now configure your interface accordingly 
<img width="866" height="629" alt="image" src="screenshot-04.png" />

##### pcap
same as af-packet 
<img width="866" height="629" alt="image" src="screenshot-05.png" />

##### comminity-id
configure that from `false` to `true`.
<img width="866" height="629" alt="image" src="screenshot-06.png" />


##### default rule path
<img width="866" height="629" alt="image" src="screenshot-07.png" />
