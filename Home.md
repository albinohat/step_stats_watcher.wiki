## Table of Contents

<ul type="none">
	<li>1. <a href="#1">Overview</a></li>
	<li><ul type="none">
		<li>1.1. <a href="#1.1">Download Links</a></li>
		<li><ul type="none">
			<li>1.1.1. <a href="#1.1.1">Python Scripts</a></li>
			<li>1.1.2. <a href="#1.1.2">Standalone Executable</a></li>
		</ul></li>
	</ul></li>
	<li>2. <a href="#2">Dependencies</a></li>
	<li><ul type="none">
		<li>2.1. <a href="#2.1">BeautifulSoup</a></li>
	</ul></li>
	<li>2. <a href="#3">Configuration</a></li>
	<li><ul type="none">
		<li>3.1. <a href="#3.1">Example Configuration File</a></li>
		<li>3.1. <a href="#3.1">Configuration File Attributes</a></li>
	</ul></li>
	<li>4. <a href="#4">Usage</a></li>
	<li><ul type="none">
		<li>4.1. <a href="#4.1">Syntax & Command-line Options</a></li>
		<li>4.2. <a href="#4.2">OBS Integration</a></li>
		<li><ul type="none">
			<li>4.2.1. <a href="#4.2.1">OBS Picture Tutorial</a></li>
		</ul></li>
	</ul></li>
</ul>

## <a name="1"></a> 1. Overview

Stepmania! Stats Watcher parses the Stats.xml file in order to write player stats to text files. The stats can then be displayed on a livestream using Open [Broadcaster Software (OBS)](https://obsproject.com/).

### <a name="1.1"></a> 1.1. Download Links

This section contains download links for osu! Stats Watcher as both a Python script and as a standalone executable. If the download links do not work automatically, right-click and choose save-as.

<a name="1.1.1"></a> Python Scripts **([Python](https://www.python.org/downloads/) required)** 

Version 2.7 - [Download](https://github.com/albinohat/step_stats_watcher/blob/master/src/2.7/step_stats_watcher.py?raw=true)  
Version 3.4 - [Download](https://github.com/albinohat/step_stats_watcher/blob/master/src/3.4/step_stats_watcher.py?raw=true) 

<a name="1.1.2"></a> Standalone Executable (Windows) - [Download](https://github.com/albinohat/step_stats_watcher/blob/master/bin/step_stats_watcher.exe?raw=true)

## <a name="2"></a> 2. Dependencies

If you are running the Python script rather than the bundled executable, you will need the following module.

### <a name="2.1"></a> 2.1. BeautifulSoup

Download and full documentation is on their [site](http://www.crummy.com/software/BeautifulSoup/).

## <a name="3"></a> 3. Configuration

Stepmania Stats Watcher uses an INI-formatted configuration file to modify its behavior and output.

### <a name="3.1"></a> 3.1. Example Configuration File

    [step_stats_watcher]
    input_stats_path=C:\Users\ayyy\AppData\Roaming\StepMania 5\Save\LocalProfiles\00000000\Stats.xml
    output_stats_path=D:\Stream\stepmania_stats.txt
    output_diff_path=D:\Streamstepmania_diff.txt
    stats_refresh=15
    diff_refresh=10

### <a name="3.2"></a> 3.2. Configuration File Attributes

All configuration file entries are required. Stepmania Stat Watcher will not run if there are missing or invalid attributes in the configuration file. 

`api_key` - An alpha-numeric string given to developers to authenticate their identities when using the osu! API. NEVER give this to anyone. When using this code or the [osu!api](https://github.com/peppy/osu-api/wiki) directly, avoid putting your API Key directly in your code. You can request an API key for your osu! account [here](https://osu.ppy.sh/p/api).  
`input_stats_path` - The full path to the Stats.xml file containing player stats.
`output_stats_path` - The full path to the file to store the stats extracted from the Stats.xml file.
`output_diff_path` - The full path to the file to store the changes in player stats.
`stats_refresh` - How often the osu!api should be queried for player stats. Must be >= 10.  
`diff_refresh`  - How long to keep changes in stats (+/- In rank, pp, accuracy) before removing them from the diff files. Must be < stats_refresh.  

## <a name="4"></a> 4. Usage

This section covers both how to run osu! Stats Watcher as well as how to integrate it with Open Broadcaster Software (OBS).

### <a name="4.1"></a> 4.1. Syntax & Command-line Options

    step_stats_watcher [options] config_file

Options  
`-h | --help` - Prints out this help."  
`-s | --stdout` - Prints out stat changes to STDOUT.  
`-v | --version` - Prints out the version you are using."  
`--no-diff` - Changes in stats won't be updated in separate text files. Stat-only mode."

`config_file` - The INI-formatted file containing the settings for the script.

### <a name="4.2"></a> 4.2. OBS Integration

Adding real-time stats to a livestream using OBS is as simple as ①, ②, ⑨! All you need to do after running Stepmania Stats Watcher is add text to your Stepmania scene in OBS and select the output text files as the text sources.

### <a name="4.2.1"></a> 4.2.1. OBS Picture Tutorial

I put together a super quick tutorial for adding the text to your stream in OBS using my current OBS scene.

**Adding a text source in OBS (Repeat this process for the diff files as well)**  
<img src="http://puu.sh/fg5g9.png"/>

**Selecting the text file for the source**  
<img src="http://puu.sh/fg5Jx.png"/>
