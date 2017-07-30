### public ACPWrapper(Program p, Func<IMyTerminalBlock, bool> collect = null)

Initializes an instance of ACPWrapper with a list of Radio antennas.

### public ACPWrapper(Program p, bool HasList, List list = null)

Initializes an instance of ACPWrapper with a list of Radio antennas.

### public ACPWrapper(Program p, IMyLaserAntenna lAntenna)

Initializes an instance of ACPWrapper with a single laser antenna (will require additional setup, see further down under SetLaserTarget tho you can also manually connect through GUI).

### public ACPWrapper(Program p, IMyRadioAntenna antenna)

Initializes an instance of ACPWrapper with a single radio antenna.

### public ACPWrapper(Program p, string antennaName)

Initializes an instance of ACPWrapper with either a radio or laser antenna depending on what it finds with the name.