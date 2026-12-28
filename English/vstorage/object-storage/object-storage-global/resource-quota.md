# Resource quota

The tables below list the limits that apply to vStorage resources in the Global Region.

## Resources <a href="#resources" id="resources"></a>

<table data-full-width="true"><thead><tr><th>Item</th><th>Limit</th><th>Description</th></tr></thead><tbody><tr><td>Project/ Root User Account</td><td>10</td><td>A Root User Account can create up to 10 projects in the Global Region</td></tr><tr><td>S3 key/ Root User Account</td><td>10</td><td>A Root User Account can create up to 10 S3 keys</td></tr><tr><td>Bucket/ Project</td><td>1000</td><td>Maximum number of buckets per project</td></tr><tr><td>Object/ Bucket</td><td>600 million</td><td>Maximum number of objects stored per bucket</td></tr><tr><td>Lifecycle rule/ Bucket</td><td>50</td><td>Maximum number of lifecycle rules per bucket</td></tr><tr><td>Temporary credentials: validity</td><td>15 minutes to 12 hours</td><td>See <a href="access-management/temporary-credentials.md">Temporary credentials</a></td></tr><tr><td>Pre-signed URL: validity</td><td>7 days</td><td>Maximum validity of a pre-signed upload URL created through vStorage API</td></tr></tbody></table>

## Bandwidth <a href="#bandwidth" id="bandwidth"></a>

<table data-full-width="true"><thead><tr><th>Region</th><th>Download BW Domestic</th><th>Download BW International</th><th>Upload BW Domestic</th><th>Upload BW International</th></tr></thead><tbody><tr><td>Global</td><td>10Gbps shared</td><td>300Mbps shared</td><td>10Gbps shared</td><td>300Mbps shared</td></tr></tbody></table>

## Request rate and concurrency <a href="#request-rate" id="request-rate"></a>

* Per IP: number of concurrent requests (similar to CCU), not requests per second

<table data-full-width="true"><thead><tr><th>Storage class</th><th>Put + Delete request</th><th>Get request</th></tr></thead><tbody><tr><td>Gold</td><td>200 concurrent/IP</td><td>500 concurrent/IP</td></tr><tr><td>Instant Archive</td><td>200 concurrent/IP</td><td>500 concurrent/IP</td></tr></tbody></table>

* Per bucket

<table data-full-width="true"><thead><tr><th>Storage class</th><th>All requests</th><th>Put request</th><th>Get request</th><th>Delete request</th></tr></thead><tbody><tr><td>Gold</td><td>4000 request/s/bucket</td><td>1500 request/s/bucket</td><td>2500 request/s/bucket</td><td>1000 request/s/bucket</td></tr><tr><td>Instant Archive</td><td>2000 request/s/bucket</td><td>800 request/s/bucket</td><td>1500 request/s/bucket</td><td>400 request/s/bucket</td></tr></tbody></table>
