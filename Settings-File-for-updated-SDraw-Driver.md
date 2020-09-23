`<settings>
  <setting name="basePosition" value="0.0 0.0 0.0"/>
  <setting name="baseRotation" value="0.0 0.0 0.0 1.0"/>
  <setting name="trackers" value="">
    <tracker bone="SpineBase" />
    <tracker bone="ElbowLeft" />
    <tracker bone="ElbowRight" />
    <tracker bone="KneeLeft" />
    <tracker bone="AnkleLeft" />
    <tracker bone="KneeRight" />
    <tracker bone="AnkleRight" />
    <tracker bone="SpineShoulder" />
	<!--These are the maximum 8 trackers that can be used in NeosVR-->
  </setting>
</settings>`

Simply copy this over the settings.xml file, don't copy over the baserotation or baseposition lines unless you want to re-calibrate...