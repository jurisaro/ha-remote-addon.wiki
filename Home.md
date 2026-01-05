<h1 data-start="312" data-end="336">HA Remote Relay – Wiki</h1>
<h2 data-start="338" data-end="356">1. Introduction</h2>
<p data-start="358" data-end="556">HA Remote Relay is a secure outbound relay solution for Home Assistant.<br data-start="429" data-end="432">
It enables remote access to Home Assistant instances without exposing inbound ports or requiring router or firewall changes.</p>
<p data-start="558" data-end="603">The system is designed for environments with:</p>
<ul data-start="604" data-end="725">
<li data-start="604" data-end="618">
<p data-start="606" data-end="618">NAT or CGNAT</p>
</li>
<li data-start="619" data-end="649">
<p data-start="621" data-end="649">Restricted firewall policies</p>
</li>
<li data-start="650" data-end="684">
<p data-start="652" data-end="684">No control over upstream routing</p>
</li>
<li data-start="685" data-end="725">
<p data-start="687" data-end="725">Security-first deployment requirements</p>
</li>
</ul>
<p data-start="727" data-end="776">The project is currently in a public pilot phase.</p>
<hr data-start="778" data-end="781">
<h2 data-start="783" data-end="810">2. Architecture Overview</h2>
<p data-start="812" data-end="857">The solution consists of two main components:</p>
<ol data-start="859" data-end="1120">
<li data-start="859" data-end="984">
<p data-start="862" data-end="984"><strong data-start="862" data-end="902">Relay Client (Home Assistant Add-on)</strong><br data-start="902" data-end="905">
Runs inside Home Assistant and establishes a persistent outbound connection.</p>
</li>
<li data-start="986" data-end="1120">
<p data-start="989" data-end="1120"><strong data-start="989" data-end="1006">Relay Service</strong><br data-start="1006" data-end="1009">
Receives inbound user traffic and routes it back to the correct device through the existing outbound tunnel.</p>
</li>
</ol>
<h3 data-start="1122" data-end="1154">Key architectural principles</h3>
<ul data-start="1156" data-end="1382">
<li data-start="1156" data-end="1216">
<p data-start="1158" data-end="1216">All connections are initiated from the Home Assistant side</p>
</li>
<li data-start="1217" data-end="1269">
<p data-start="1219" data-end="1269">No inbound connectivity to the Home Assistant host</p>
</li>
<li data-start="1270" data-end="1312">
<p data-start="1272" data-end="1312">Device identity is explicit and enforced</p>
</li>
<li data-start="1313" data-end="1382">
<p data-start="1315" data-end="1382">The relay is stateless with respect to Home Assistant configuration</p>
</li>
</ul>
<hr data-start="1384" data-end="1387">
<h2 data-start="1389" data-end="1414">3. Device Registration</h2>
<p data-start="1416" data-end="1489">Before using the add-on, each Home Assistant instance must be registered.</p>
<h3 data-start="1491" data-end="1515">Registration process</h3>
<ol data-start="1517" data-end="1691">
<li data-start="1517" data-end="1586">
<p data-start="1520" data-end="1541">Create an account at:</p>
<pre class="overflow-visible! px-0!" data-start="1545" data-end="1586"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>https:</span><span><span class="hljs-comment">//panel.myhalink.com</span></span><span>
</span></span></code></div></div></pre>
</li>
<li data-start="1588" data-end="1613">
<p data-start="1591" data-end="1613">Register a new device.</p>
</li>
<li data-start="1615" data-end="1691">
<p data-start="1618" data-end="1643">The portal will generate:</p>
<ul data-start="1647" data-end="1691">
<li data-start="1647" data-end="1660">
<p data-start="1649" data-end="1660"><code data-start="1649" data-end="1660">relay_url</code></p>
</li>
<li data-start="1664" data-end="1677">
<p data-start="1666" data-end="1677"><code data-start="1666" data-end="1677">device_id</code></p>
</li>
<li data-start="1681" data-end="1691">
<p data-start="1683" data-end="1691"><code data-start="1683" data-end="1691">secret</code></p>
</li>
</ul>
</li>
</ol>
<p data-start="1693" data-end="1753">Each Home Assistant instance must have its own device entry.</p>
<h3 data-start="1755" data-end="1774">Important notes</h3>
<ul data-start="1776" data-end="1910">
<li data-start="1776" data-end="1820">
<p data-start="1778" data-end="1820">Do not reuse credentials between instances</p>
</li>
<li data-start="1821" data-end="1864">
<p data-start="1823" data-end="1864">Treat the device secret as sensitive data</p>
</li>
<li data-start="1865" data-end="1910">
<p data-start="1867" data-end="1910">Lost secrets must be rotated via the portal</p>
</li>
</ul>
<hr data-start="1912" data-end="1915">
<h2 data-start="1917" data-end="1935">4. Installation</h2>
<h3 data-start="1937" data-end="1962">Adding the repository</h3>
<p data-start="1964" data-end="1982">In Home Assistant:</p>
<pre class="overflow-visible! px-0!" data-start="1984" data-end="2040"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>Settings → </span><span><span class="hljs-keyword">Add</span></span><span>-ons → </span><span><span class="hljs-keyword">Add</span></span><span>-</span><span><span class="hljs-keyword">on</span></span><span> Store → Repositories
</span></span></code></div></div></pre>
<p data-start="2042" data-end="2046">Add:</p>
<pre class="overflow-visible! px-0!" data-start="2047" data-end="2102"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>https:</span><span><span class="hljs-comment">//github.com/jurisaro/ha-remote-addon.git</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2104" data-end="2193">After adding the repository, the <strong data-start="2137" data-end="2160">Remote Relay Client</strong> add-on will appear in the store.</p>
<hr data-start="2195" data-end="2198">
<h2 data-start="2200" data-end="2219">5. Configuration</h2>
<p data-start="2221" data-end="2276">Configuration is done via the Home Assistant add-on UI.</p>
<h3 data-start="2278" data-end="2301">Required parameters</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Parameter | Description
-- | --
relay_url | Relay service endpoint
device_id | Unique identifier for this HA instance
secret | Per-device authentication secret

</div></div>
<h3 data-start="2509" data-end="2537">Configuration guidelines</h3>
<ul data-start="2539" data-end="2671">
<li data-start="2539" data-end="2582">
<p data-start="2541" data-end="2582">Each device must use a unique <code data-start="2571" data-end="2582">device_id</code></p>
</li>
<li data-start="2583" data-end="2615">
<p data-start="2585" data-end="2615">Secrets should never be shared</p>
</li>
<li data-start="2616" data-end="2671">
<p data-start="2618" data-end="2671">Configuration changes require a restart of the add-on</p>
</li>
</ul>
<hr data-start="2673" data-end="2676">
<h2 data-start="2678" data-end="2704">6. Connection Lifecycle</h2>
<ol data-start="2706" data-end="2913">
<li data-start="2706" data-end="2744">
<p data-start="2709" data-end="2744">Add-on starts inside Home Assistant</p>
</li>
<li data-start="2745" data-end="2795">
<p data-start="2748" data-end="2795">Outbound connection to the relay is established</p>
</li>
<li data-start="2796" data-end="2826">
<p data-start="2799" data-end="2826">Device identity is verified</p>
</li>
<li data-start="2827" data-end="2859">
<p data-start="2830" data-end="2859">The connection remains active</p>
</li>
<li data-start="2860" data-end="2913">
<p data-start="2863" data-end="2913">Incoming requests are forwarded through the tunnel</p>
</li>
</ol>
<p data-start="2915" data-end="2991">If the connection drops, the add-on will attempt to reconnect automatically.</p>
<hr data-start="2993" data-end="2996">
<h2 data-start="2998" data-end="3018">7. Security Model</h2>
<p data-start="3020" data-end="3075">This project follows a minimal-exposure security model.</p>
<h3 data-start="3077" data-end="3098">Design principles</h3>
<ul data-start="3100" data-end="3225">
<li data-start="3100" data-end="3128">
<p data-start="3102" data-end="3128">Outbound-only connectivity</p>
</li>
<li data-start="3129" data-end="3159">
<p data-start="3131" data-end="3159">Explicit device allowlisting</p>
</li>
<li data-start="3160" data-end="3190">
<p data-start="3162" data-end="3190">Device-scoped authentication</p>
</li>
<li data-start="3191" data-end="3225">
<p data-start="3193" data-end="3225">Reduced attack surface by design</p>
</li>
</ul>
<h3 data-start="3227" data-end="3252">Endpoint restrictions</h3>
<p data-start="3254" data-end="3425">Certain Home Assistant endpoints are intentionally restricted or unavailable through the relay to reduce risk.<br data-start="3364" data-end="3367">
Details of these restrictions are not publicly documented.</p>
<hr data-start="3427" data-end="3430">
<h2 data-start="3432" data-end="3449">8. Limitations</h2>
<p data-start="3451" data-end="3479">Current limitations include:</p>
<ul data-start="3481" data-end="3687">
<li data-start="3481" data-end="3524">
<p data-start="3483" data-end="3524">The service depends on relay availability</p>
</li>
<li data-start="3525" data-end="3576">
<p data-start="3527" data-end="3576">Not all Home Assistant endpoints may be supported</p>
</li>
<li data-start="3577" data-end="3633">
<p data-start="3579" data-end="3633">High-bandwidth or long-lived streams may be restricted</p>
</li>
<li data-start="3634" data-end="3687">
<p data-start="3636" data-end="3687">This is not intended to replace a full VPN solution</p>
</li>
</ul>
<hr data-start="3689" data-end="3692">
<h2 data-start="3694" data-end="3718">9. Pilot Phase Status</h2>
<p data-start="3720" data-end="3768">This project is in an active public pilot phase.</p>
<p data-start="3770" data-end="3788">During this phase:</p>
<ul data-start="3789" data-end="3915">
<li data-start="3789" data-end="3806">
<p data-start="3791" data-end="3806">APIs may change</p>
</li>
<li data-start="3807" data-end="3847">
<p data-start="3809" data-end="3847">Service availability is not guaranteed</p>
</li>
<li data-start="3848" data-end="3880">
<p data-start="3850" data-end="3880">Feedback is actively collected</p>
</li>
<li data-start="3881" data-end="3915">
<p data-start="3883" data-end="3915">Features may be added or removed</p>
</li>
</ul>
<p data-start="3917" data-end="3996">Users should not rely on the service for critical infrastructure at this stage.</p>
<hr data-start="3998" data-end="4001">
<h2 data-start="4003" data-end="4025">10. Troubleshooting</h2>
<h3 data-start="4027" data-end="4054">Add-on does not connect</h3>
<ul data-start="4056" data-end="4200">
<li data-start="4056" data-end="4103">
<p data-start="4058" data-end="4103">Verify <code data-start="4065" data-end="4076">relay_url</code>, <code data-start="4078" data-end="4089">device_id</code>, and <code data-start="4095" data-end="4103">secret</code></p>
</li>
<li data-start="4104" data-end="4151">
<p data-start="4106" data-end="4151">Ensure the device is registered in the portal</p>
</li>
<li data-start="4152" data-end="4172">
<p data-start="4154" data-end="4172">Restart the add-on</p>
</li>
<li data-start="4173" data-end="4200">
<p data-start="4175" data-end="4200">Check Home Assistant logs</p>
</li>
</ul>
<h3 data-start="4202" data-end="4235">Connection drops unexpectedly</h3>
<ul data-start="4237" data-end="4365">
<li data-start="4237" data-end="4268">
<p data-start="4239" data-end="4268">Check local network stability</p>
</li>
<li data-start="4269" data-end="4300">
<p data-start="4271" data-end="4300">Verify system time is correct</p>
</li>
<li data-start="4301" data-end="4321">
<p data-start="4303" data-end="4321">Restart the add-on</p>
</li>
<li data-start="4322" data-end="4365">
<p data-start="4324" data-end="4365">Review relay service status in the portal</p>
</li>
</ul>
<hr data-start="4367" data-end="4370">
<h2 data-start="4372" data-end="4393">11. Uninstallation</h2>
<ol data-start="4395" data-end="4502">
<li data-start="4395" data-end="4413">
<p data-start="4398" data-end="4413">Stop the add-on</p>
</li>
<li data-start="4414" data-end="4450">
<p data-start="4417" data-end="4450">Uninstall it via the Add-on Store</p>
</li>
<li data-start="4451" data-end="4502">
<p data-start="4454" data-end="4502">Optionally delete the device entry in the portal</p>
</li>
</ol>
<p data-start="4504" data-end="4562">No changes are required on the Home Assistant host system.</p>
<hr data-start="4564" data-end="4567">
<h2 data-start="4569" data-end="4596">12. Support and Feedback</h2>
<p data-start="4598" data-end="4673">For account management, device registration, and service-related questions:</p>
<pre class="overflow-visible! px-0!" data-start="4675" data-end="4710"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(--spacing(9)+var(--header-height))] @w-xl/main:top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>https:</span><span><span class="hljs-comment">//panel.myhalink.com</span></span><span>
</span></span></code></div></div></pre>
<p data-start="4712" data-end="4791">Feedback from pilot users is welcome and helps shape the future of the project.</p>
