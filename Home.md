<p><strong>Log in</strong></p>
<p>Navigate to <a href="https://cloud.elastic.co/">https://cloud.elastic.co/</a> and log in or sign up for a free (as in no credit card needed!) trial</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694577-33ad18f6-b373-11e7-80ef-1f6e61b37c2d.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694577-33ad18f6-b373-11e7-80ef-1f6e61b37c2d.png" alt="ScreenShot2017-10-16at9.48.16AM" style="max-width:100%;"></a></p>
<p><strong>Create a cluster</strong></p>
<p>You can accept the defaults, there is one option in there to ask for high availability across two data centers, this time I just took the default</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694578-33bd5946-b373-11e7-8fb4-34f33657a979.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694578-33bd5946-b373-11e7-8fb4-34f33657a979.png" alt="ScreenShot2017-10-16at9.48.38AM" style="max-width:100%;"></a></p>
<p><strong>Don't Panic</strong></p>
<p>I know it mentions $120 per month, that is if you decide to keep it.  They will not bill you automatically, in fact they will ask you at the end if you want to subscribe and will even store your data for a bit after the 14 days</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694579-33cee788-b373-11e7-89f8-05df1d7e1b8e.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694579-33cee788-b373-11e7-89f8-05df1d7e1b8e.png" alt="ScreenShot2017-10-16at9.49.37AM" style="max-width:100%;"></a></p>
<p><strong>Store your password in a safe place</strong></p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694580-33d9f3d0-b373-11e7-9e4a-213e5747e944.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694580-33d9f3d0-b373-11e7-9e4a-213e5747e944.png" alt="ScreenShot2017-10-16at9.50.20AM" style="max-width:100%;"></a></p>
<p><strong>Save this URL</strong></p>
<p>Take note of your endpoint, this is where you will send data to</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694581-33e88ac6-b373-11e7-8704-46127606fc06.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694581-33e88ac6-b373-11e7-8704-46127606fc06.png" alt="ScreenShot2017-10-16at9.50.59AM" style="max-width:100%;"></a></p>
<p><strong>Save your Kibana URL</strong></p>
<p>The Kibana URL is under Configuration</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694582-33fabcd2-b373-11e7-88f1-af4724891d7f.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694582-33fabcd2-b373-11e7-88f1-af4724891d7f.png" alt="ScreenShot2017-10-16at9.55.13AM" style="max-width:100%;"></a></p>
<p><strong>Connect to Kibana</strong></p>
<p>Log in as user <strong>elastic</strong> with the password you wrote down above</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694583-340a21ea-b373-11e7-947c-10cbea71790f.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694583-340a21ea-b373-11e7-947c-10cbea71790f.png" alt="ScreenShot2017-10-16at9.59.59AM" style="max-width:100%;"></a></p>
<p><strong>Ignore the index warning</strong></p>
<p>When you send data in you will be able to choose a default index, don't worry about this for now.  Click on Management in the left navigation, and then on Management in the breadcrumbs on the right</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694584-3418e392-b373-11e7-95c5-8146ddceac13.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694584-3418e392-b373-11e7-95c5-8146ddceac13.png" alt="ScreenShot2017-10-16at10.00.25AM" style="max-width:100%;"></a></p>
<p><strong>Closeup of the right side breadcrumb</strong></p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694585-3428af66-b373-11e7-9dbf-1016fab56941.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694585-3428af66-b373-11e7-9dbf-1016fab56941.png" alt="ScreenShot2017-10-16at10.01.35AM" style="max-width:100%;"></a></p>
<p><strong>See the docs on authentication</strong></p>
<p>There are docs for setting up authentication (try not to make every account a superuser!) at <a href="http://bit.ly/2zuiaRz">http://bit.ly/2zuiaRz</a> .  The Logstash account does not need very many privileges, but does need to be able to create indexes and write to them.</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694586-34387edc-b373-11e7-8036-91d029631b1c.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694586-34387edc-b373-11e7-8036-91d029631b1c.png" alt="ScreenShot2017-10-16at10.15.21AM" style="max-width:100%;"></a></p>
<p><strong>Create a Role with X-Pack</strong></p>
<p>Back in Kibana, under Management, Management click on Roles</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694588-345c8c1e-b373-11e7-93ac-b0f0580a5e0e.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694588-345c8c1e-b373-11e7-93ac-b0f0580a5e0e.png" alt="ScreenShot2017-10-16at10.19.29AM" style="max-width:100%;"></a></p>
<p><strong>Create a logstash_writer role</strong></p>
<p>In the <strong>Name</strong> and <strong>Indices</strong> fields you type in the role name and either a specific index name, or a wildcard.  I use this role for multiple Logstash streams, so I use a wildcard (see below).  Check the box for the <strong>manage_index_templates</strong> Cluster Privilege, and then click in the Index Privileges box and choose the privileges below (which match the docs we looked at above)</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694587-344b0c14-b373-11e7-816c-6b6b7a92df20.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694587-344b0c14-b373-11e7-816c-6b6b7a92df20.png" alt="ScreenShot2017-10-16at10.19.09AM" style="max-width:100%;"></a></p>
<p><strong>Add a user</strong></p>
<p>Add a user with the role created above.  I use the suffix <strong>_agent</strong> to indicate that a process running on an external machine is using this account.  Store the username and password with the rest of your notes.</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694589-346d6d0e-b373-11e7-8c87-4004669ad2c8.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694589-346d6d0e-b373-11e7-8c87-4004669ad2c8.png" alt="ScreenShot2017-10-16at10.21.18AM" style="max-width:100%;"></a></p>
<p><strong>Get some data</strong></p>
<p>I like to use known sample data that is pretty common.  Generally I use either syslog data or Apache HTTP Server logs.  There is a sample data set and tutorial at <a href="http://bit.ly/2ijecXK">http://bit.ly/2ijecXK</a> .  In fact, I recommend going through the tutorial later to learn about using Kibana templates and geoip (it is a great tutorial).  For now, just grab the Appache HTTP Server logs and Logstash config files.</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694591-348b554e-b373-11e7-92c8-6a4cfa4b15c4.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694591-348b554e-b373-11e7-92c8-6a4cfa4b15c4.png" alt="ScreenShot2017-10-16at10.27.11AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694592-349a2f74-b373-11e7-8271-89c9d60cb753.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694592-349a2f74-b373-11e7-8271-89c9d60cb753.png" alt="ScreenShot2017-10-16at10.29.05AM" style="max-width:100%;"></a></p>
<p>c</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694595-34bd3ae6-b373-11e7-9f4e-b7701d64b484.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694595-34bd3ae6-b373-11e7-9f4e-b7701d64b484.png" alt="ScreenShot2017-10-16at10.30.25AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694596-34ccfed6-b373-11e7-8154-124c0b634258.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694596-34ccfed6-b373-11e7-8154-124c0b634258.png" alt="ScreenShot2017-10-16at10.29.36AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694597-34de3f66-b373-11e7-9c14-a4de7c29522a.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694597-34de3f66-b373-11e7-9c14-a4de7c29522a.png" alt="ScreenShot2017-10-16at10.39.22AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694598-34ee1e04-b373-11e7-868e-5987820fd391.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694598-34ee1e04-b373-11e7-868e-5987820fd391.png" alt="ScreenShot2017-10-16at10.39.44AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694602-354a1466-b373-11e7-88c7-3d2f98018f3a.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694602-354a1466-b373-11e7-88c7-3d2f98018f3a.png" alt="ScreenShot2017-10-16at11.19.39AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694601-3538f3b6-b373-11e7-945d-5f5d1d71f331.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694601-3538f3b6-b373-11e7-945d-5f5d1d71f331.png" alt="ScreenShot2017-10-16at11.19.11AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694603-3560d6b0-b373-11e7-84c6-64f58d529551.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694603-3560d6b0-b373-11e7-84c6-64f58d529551.png" alt="ScreenShot2017-10-16at11.20.16AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694604-356e518c-b373-11e7-80e0-23c3a61d6637.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694604-356e518c-b373-11e7-80e0-23c3a61d6637.png" alt="ScreenShot2017-10-16at11.25.31AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694605-357a7bc4-b373-11e7-923c-07cfcfae9c7f.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694605-357a7bc4-b373-11e7-923c-07cfcfae9c7f.png" alt="ScreenShot2017-10-16at11.27.01AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694606-3586805e-b373-11e7-916c-5dc3556adc72.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694606-3586805e-b373-11e7-916c-5dc3556adc72.png" alt="ScreenShot2017-10-16at11.37.27AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694607-3598b9b8-b373-11e7-915e-d188b7d25211.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694607-3598b9b8-b373-11e7-915e-d188b7d25211.png" alt="ScreenShot2017-10-16at11.37.43AM" style="max-width:100%;"></a></p>
<p>b</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694608-35a8bc1e-b373-11e7-8f31-83dcd90c33dd.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694608-35a8bc1e-b373-11e7-8f31-83dcd90c33dd.png" alt="ScreenShot2017-10-16at11.37.53AM" style="max-width:100%;"></a></p>
<p>a</p>
<p>a<a href="https://user-images.githubusercontent.com/25182304/31694609-35c733f6-b373-11e7-902d-d9271269770c.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694609-35c733f6-b373-11e7-902d-d9271269770c.png" alt="ScreenShot2017-10-16at11.38.34AM" style="max-width:100%;"></a></p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694610-35e2cd64-b373-11e7-92cc-e17ce945af74.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694610-35e2cd64-b373-11e7-92cc-e17ce945af74.png" alt="ScreenShot2017-10-16at11.48.25AM" style="max-width:100%;"></a></p>
<p>a</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694611-3600c972-b373-11e7-94f7-ca77244cd51d.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694611-3600c972-b373-11e7-94f7-ca77244cd51d.png" alt="ScreenShot2017-10-16at11.48.39AM" style="max-width:100%;"></a></p>
<p>a</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694612-3610b846-b373-11e7-99bc-ce720483bc62.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694612-3610b846-b373-11e7-99bc-ce720483bc62.png" alt="ScreenShot2017-10-16at11.48.52AM" style="max-width:100%;"></a></p>
<p>a</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694614-36387f5c-b373-11e7-8ccc-ea4dbb2a382f.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694614-36387f5c-b373-11e7-8ccc-ea4dbb2a382f.png" alt="ScreenShot2017-10-16at11.49.42AM" style="max-width:100%;"></a></p>
<p>a</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694615-364a9c8c-b373-11e7-88d3-7fdd3ee05fc4.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694615-364a9c8c-b373-11e7-88d3-7fdd3ee05fc4.png" alt="ScreenShot2017-10-16at11.50.55AM" style="max-width:100%;"></a></p>
<p>a</p>
<p><a href="https://user-images.githubusercontent.com/25182304/31694616-36654442-b373-11e7-9e8f-c9be22a6825e.png" target="_blank"><img src="https://user-images.githubusercontent.com/25182304/31694616-36654442-b373-11e7-9e8f-c9be22a6825e.png" alt="ScreenShot2017-10-16at11.51.08AM" style="max-width:100%;"></a></p>
</article>