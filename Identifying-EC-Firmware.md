Finding the EC Region of an image can be as easy as opening up UEFITool and looking at the first Padding section of the BIOS region,
these often contain the EC firmware and are easily identified by their size (between 64kB and 192kB) and content
("ENE" as part of the first couple of bytes, or "A5 A5 A5 A5 A5 A5" in hexadecimal for ITE chips).
[Some Dells seem to have a specific EC region in Intel images, investigate further]