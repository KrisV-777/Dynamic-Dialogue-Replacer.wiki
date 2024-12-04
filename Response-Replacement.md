Response replacement focuses entirely on editing the NPC responses of a `Dialogue Topic`. As such, their area of operation are TopicInfo objects.

# File Structure
The `.yml` section for this editing type is `topicInfos`.
Each Response object is then defined as follows:
```yaml
id: 0x123
responses:
  - keep: false
    subtitle: "This is your new Subtitle Line for the first response in this Topic Info"
    path: path/to/root/
  - keep: false
    subtitle: "This is your new Subtitle Line for the second response in this Topic Info"
    path: path/to/root/
conditions:
  - GetIsReference Player == 0 AND
voices:
  - 0x456
  - 0xABC
random: true
cut: false
```


