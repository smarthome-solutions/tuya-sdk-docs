# IPC SDK Test Cases (Reference)

# IPC SDK Test Cases (Reference)
This topic describes the core test cases of IPC SDK and denotes key features to be tested. These cases are provided for your reference during test design.

<table>
    <thead>
        <tr>
            <th>Feature</th>
            <th>Test item</th>
            <th>Test point</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="2"><a href="https://developer.tuya.com/en/docs/app-development/homedevice?id=Ka6nuvycmhp9e">Determine device types and P2P types</a></td>
            <td>Determine the type of device.</td>
            <td>
                <ul>
                    <li>The device is an IP camera (IPC).</li>
                    <li>The device is not an IPC.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Determine the P2P type.</td>
            <td>None.</td>
        </tr>
        <tr>
            <td rowspan=""><a href="https://developer.tuya.com/en/docs/app-development/wificonfig?id=Ka6nuvychhwmb">Device pairing and binding mode</a></td>
            <td>Determine the pairing mode.</td>
            <td>
                <ul>
                    <li>Determine the Wi-Fi Easy Connect (EZ) mode.</li>
                    <li>Determine the access point (AP) mode.</li>
                    <li>Determine the QR code mode.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td rowspan="6"><a href="https://developer.tuya.com/en/docs/app-development/livestream?id=Ka6nuvynnjk7h">Live video streaming</a></td>
            <td>Test different P2P connection modes.</td>
            <td>
                <ul>
                    <li>`0`: automatically selected.</li>
                    <li>`1`: internet connections prioritized.</li>
                    <li>`3`: local area network (LAN) connections prioritized.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test the video effect.</td>
            <td>
                <ul>
                    <li>Render videos as expected.</li>
                    <li>Switch between video definition modes:<ul>
                            <li>High definition (HD)</li>
                            <li>Standard definition (SD)</li>
                        </ul>
                    </li>
                    <li>Query the video definition mode.</li>
                    <li>Double-tap a video screen to zoom in or out.</li>
                    <li>Test the audio and video effect.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test video recording.</td>
            <td>
                <ul>
                    <li>                        Test the effect of HD video recording:<ul>
                            <li>Video recording effect with audio</li>
                            <li>Video recording effect in silent mode</li>
                        </ul>
                    </li>
                    <li>                        Test the effect of SD video recording:<ul>
                            <li>Video recording effect with audio</li>
                            <li>Video recording effect in silent mode</li>
                        </ul>
                    </li>
                    <li>Check the access to read and write storage of mobile phones.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test image capture.</td>
            <td>
                <ul>
                    <li>Test the effect of HD image capture:</li>
                    <li>Test the effect of SD image capture:</li>
                    <li>Check the access to read and write storage of mobile phones.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Swipe the view area to adjust the orientation supported by pan-tilt-zoom (PTZ).</td>
            <td>
                <ul>
                    <li>`0`: upward.</li>
                    <li>`2`: rightward.</li>
                    <li>`4`: downward.</li>
                    <li>`6`: leftward.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test P2P connections.</td>
            <td>
                <ul>
                    <li>Print the error code returned after a P2P connection failed.</li>
                    <li>Unregister a P2P object.</li>
                    <li>Delete a P2P object.</li>
                    <li>Invoke the callback for P2P connection status.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td rowspan="3"><a href="https://developer.tuya.com/en/docs/app-development/avfunction?id=Ka6nuvucjujar">Audio and video</a></td>
            <td>Get device capabilities.</td>
            <td>
                <ul>
                    <li>Query the supported number of streams.</li>
                    <li>Query the default definition.</li>
                    <li>Query the support for a speaker.</li>
                    <li>Query the support for a pickup.</li>
                    <li>Query the default video talk mode.</li>
                    <li>Query the support for switching between video talk modes.</li>
                    <li>Query the raw P2P configurations.</li>
                    <li>Query the supported play speed.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test intelligent video analytics (IVA).</td>
            <td>
                <ul>
                    <li>Check whether IVA is supported.</li>
                    <li>Turn on or off IVA.</li>
                    <li>Test the settings of colors, strokes, and flash effects.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test the audio effect.</td>
            <td>
                <ul>
                    <li>Test the speaker effect:<ul>
                            <li>One-way talk</li>
                            <li>Switch between the speaker and earpiece modes</li>
                        </ul>
                    </li>
                    <li>Test the microphone effect:<ul>
                            <li>One-way talk</li>
                        </ul>
                    </li>
                    <li>Test the microphone permission.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td rowspan="5"><a href="https://developer.tuya.com/en/docs/app-development/playback?id=Ka6nuvyi69kwd">Playback of video footage on an SD card</a></td>
            <td>Test the effect of video recording and playback.</td>
            <td>
                <ul>
                    <li>Test playback of video footage:<ul>
                            <li>Turn off the speaker:<ul>
                                    <li>Effect of video footage playback</li>
                                    <li>Effect of video recording</li>
                                </ul>
                            </li>
                            <li>Turn on the speaker:<ul>
                                    <li>Effect of video footage playback</li>
                                    <li>Effect of video recording</li>
                                </ul>
                            </li>
                            <li>Test the effect of image capture.</li>
                            <li>Pause or resume playback.</li>
                        </ul>
                    </li>
                    <li>Test the playback speed capabilities:<ul>
                            <li>0.5x:<ul>
                                    <li>Effect of video playback</li>
                                    <li>Effect of video recording</li>
                                </ul>
                            </li>
                            <li>2x:<ul>
                                    <li>Effect of video playback</li>
                                    <li>Effect of video recording</li>
                                </ul>
                            </li>
                            <li>4x:<ul>
                                    <li>Effect of video playback</li>
                                    <li>Effect of video recording</li>
                                </ul>
                            </li>
                            <li>8x:<ul>
                                    <li>Effect of video playback</li>
                                    <li>Effect of video recording</li>
                                </ul>
                            </li>
                        </ul>
                    </li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test downloading playback files.</td>
            <td>
                <ul>
                    <li>Start a download task.</li>
                    <li>Pause or resume a download task.</li>
                    <li>Cancel a download task.</li>
                    <li>Finish a download task.</li>
                    <li>A download task is failed.</li>
                    <li>Test the effect of the downloaded audio and videos.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Delete playback files.</td>
            <td>
                <ul>
                    <li>Check whether files can be queried before deletion.</li>
                    <li>Delete the target files.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Switch between dates.</td>
            <td>
                <ul>
                    <li>Switching to dates with data is allowed.</li>
                    <li>Switching to dates without data is not allowed.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test the playback logic.</td>
            <td>
                <ul>
                    <li>Swipe to play back videos.</li>
                    <li>Automatically play back videos.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td rowspan="10"><a href="https://developer.tuya.com/en/docs/app-development/cloudvideo?id=Ka8jmlr80b5fa">Cloud storage for videos</a></td>
            <td>Check the subscription status.</td>
            <td>Check whether cloud storage for videos is purchased.</td>
        </tr>
        <tr>
            <td>Test playback of cloud-stored videos.</td>
            <td>
                <ul>
                    <li>Turn off the speaker:<ul>
                            <li>Effect of video footage playback</li>
                            <li>Effect of video recording</li>
                        </ul>
                    </li>
                    <li>Turn on the speaker:<ul>
                            <li>Effect of video footage playback</li>
                            <li>Effect of video recording</li>
                        </ul>
                    </li>
                    <li>Test the effect of image capture.</li>
                    <li>Pause or resume playback.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test the list of cloud storage events.</td>
            <td>
                <ul>
                    <li>Display the list of cloud storage events.</li>
                    <li>Test whether playback events match the actual playback operations.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Set the playback speed.</td>
            <td>
                <ul>
                    <li>2x:<ul>
                            <li>Effect of video playback</li>
                            <li>Effect of video recording</li>
                        </ul>
                    </li>
                    <li>4x:<ul>
                            <li>Effect of video playback</li>
                            <li>Effect of video recording</li>
                        </ul>
                    </li>
                    <li>8x:<ul>
                            <li>Effect of video playback</li>
                            <li>Effect of video recording</li>
                        </ul>
                    </li>
                    <li>16x:<ul>
                            <li>Effect of video playback</li>
                            <li>Effect of video recording</li>
                        </ul>
                    </li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Switch between dates.</td>
            <td>
                <ul>
                    <li>Switching to dates with data is allowed.</li>
                    <li>Switching to dates without data is not allowed.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test the playback logic.</td>
            <td>
                <ul>
                    <li>Swipe to play back videos.</li>
                    <li>Automatically play back videos.</li>
                    <li>Navigate from the list of events.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test AI-enabled cloud storage.</td>
            <td>
                <ul>
                    <li>Test AI-enabled cloud storage events.</li>
                    <li>Filter AI-enabled cloud storage data.</li>
                    <li>Display the timeline of AI-enabled cloud storage.</li>
                    <li>Play back videos in AI-enabled cloud storage.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Download cloud-stored files.</td>
            <td>
                <ul>
                    <li>Start a download task.</li>
                    <li>Pause or resume a download task.</li>
                    <li>Cancel a download task.</li>
                    <li>Finish a download task.</li>
                    <li>Test the effect of the downloaded audio and videos.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Delete cloud-stored files.</td>
            <td>
                <ul>
                    <li>Check whether files can be queried before deletion.</li>
                    <li>                        Delete the target files:<ul>
                            <li>Delete historical files or those generated on the current day.</li>
                            <li>Delete all or part of the files.</li>
                        </ul>
                    </li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test the cloud storage debugging tool.</td>
            <td>
                <ul>
                    <li>Test playback of cloud-stored videos.</li>
                    <li>Display the images of cloud storage events.</li>
                    <li>Test events without video clips.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td rowspan="6"><a href="https://developer.tuya.com/en/docs/app-development/ptzcontrol?id=Ka6nxw2ky6knr">Vertical services with PTZ</a></td>
            <td>Test PTZ control.</td>
            <td>
                <ul>
                    <li>Register and remove a listener for PTZ.</li>
                    <li>Control rotation.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Adjust the focal length.</td>
            <td>
                <ul>
                    <li>Zoom in or out.</li>
                    <li>Start or stop zooming.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test site favorites.</td>
            <td>
                <ul>
                    <li>Add a site favorite.</li>
                    <li>Delete a site favorite.</li>
                    <li>Edit a site favorite.</li>
                    <li>Check a site favorite.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test the auto-patrol feature.</td>
            <td>
                <ul>
                    <li>Turn on or off the auto-patrol feature:<ul>
                            <li>On</li>
                            <li>Off</li>
                        </ul>
                    </li>
                    <li>Switch between the auto-patrol modes:<ul>
                            <li>Panoramic</li>
                            <li>Test site favorites.</li>
                        </ul>
                    </li>
                    <li>Query the auto-patrol status<ul>
                            <li>Panoramic</li>
                            <li>Test site favorites.</li>
                            <li>Not in auto-patrol mode</li>
                        </ul>
                    </li>
                    <li>Set auto-patrol schedules:<ul>
                            <li>All day</li>
                            <li>Custom</li>
                        </ul>
                    </li>
                    <li>Check the time when an auto-patrol schedule takes effect.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test motion tracking.</td>
            <td>
                <ul>
                    <li>Check the switch status.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test preset points.</td>
            <td>
                <ul>
                    <li>Add a preset point.</li>
                    <li>Delete a preset point.</li>
                    <li>Edit a preset point.</li>
                    <li>View a preset point.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td rowspan="3"><a href="https://developer.tuya.com/en/docs/app-development/android-doorbell?id=Kalemt2dq2tjw">Doorbell call</a></td>
            <td>Test doorbell calls with videos.</td>
            <td>
                <ul>
                    <li>Test status of the video streaming interface for a doorbell call.</li>
                    <li>Test the video talk during a doorbell call.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test doorbell calls with images.</td>
            <td>
                <ul>
                    <li>Display an image notification of a doorbell call.</li>
                    <li>Test the talk during a doorbell call.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Test the states of doorbell calls.</td>
            <td>
                <ul>
                    <li>A doorbell call event is received.</li>
                    <li>The device hangs up the call.</li>
                    <li>A doorbell call is answered by another user.</li>
                    <li>A doorbell call is canceled.</li>
                    <li>A doorbell call is answered.</li>
                    <li>A doorbell call is rejected.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td rowspan="4"><a href="https://developer.tuya.com/en/docs/app-development/doorbell?id=Ka6nxw2gncv8t">Low power doorbell</a></td>
            <td>Determine whether a device is a low power doorbell.</td>
            <td>None.</td>
        </tr>
        <tr>
            <td>Wake up a low power device from sleep mode.</td>
            <td>None.</td>
        </tr>
        <tr>
            <td>Push a doorbell call. For more information, see <a href="https://developer.tuya.com/en/docs/app-development/android-doorbell?id=Kalemt2dq2tjw">Doorbell Call Service</a>.</td>
            <td>None.</td>
        </tr>
        <tr>
            <td>Manage batteries. For more information, see <a href="https://developer.tuya.com/en/docs/app-development/doorbell?id=Ka6nxw2gncv8t#title-6-Battery%20management">Battery Management</a>.</td>
            <td>None.</td>
        </tr>
        <tr>
            <td rowspan="2">IPC settings</td>
            <td>Manage SD cards.</td>
            <td>
                <ul>
                    <li>Query SD card status.</li>
                    <li>Format an SD card.</li>
                    <li>Query the capacity of an SD card.</li>
                    <li>Turn on or off local recording.</li>
                    <li>Switch between recording triggered by events and continuous local recording.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>Device control</td>
            <td>
                <ul>
                    <li>Test basic device features:<ul>
                            <li>Status indicator</li>
                            <li>Video flipping</li>
                            <li>Time watermark</li>
                            <li>Privacy mode</li>
                            <li>Infrared night vision</li>
                        </ul>
                    </li>
                    <li>Test motion detection alerts:<ul>
                            <li>Human shape detection</li>
                            <li>Sound detection</li>
                            <li>Pet detection</li>
                            <li>Motion detection</li>
                            <li>Timer</li>
                        </ul>
                    </li>
                    <li>Manage SD cards.</li>
                    <li>Test PTZ control.</li>
                    <li>Test specific low power features:<ul>
                            <li>Report the battery level.</li>
                            <li>Generate a low battery alert.</li>
                            <li>Check the power supply mode:<ul>
                                    <li>Powered by batteries</li>
                                    <li>Connected to mains power</li>
                                </ul>
                            </li>
                            <li>Check the status of a battery lock:<ul>
                                    <li>Locked</li>
                                    <li>Unlocked</li>
                                </ul>
                            </li>
                        </ul>
                    </li>
                </ul>
            </td>
        </tr>
        <tr>
            <td rowspan="4" ><a href="https://developer.tuya.com/en/docs/app-development/messagelist?id=Ka8jmlpa0nkn1"> List of IPC messages</a></td>
            <td>Query the types of messages.</td>
            <td>
                <ul>
                    <li>Determine video messages.</li>
                    <li>Determine image messages.</li>
                    <li>Determine text messages.</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td>View details of a message.</td>
            <td>None.</td>
        </tr>
        <tr>
            <td>Query and filter the alert calendar.</td>
            <td>None.</td>
        </tr>
        <tr>
            <td>Delete messages.</td>
            <td>None.</td>
        </tr>
    </tbody>
</table>