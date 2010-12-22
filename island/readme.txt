This directory contains the data files used to create the csisland demo.

The directory is organized in different sub-directories:

* l3dt: project files for the L3DT terrain editor (http://www.bundysoft.com/L3DT/). This editor is used to generate the heightmap of the island. It has been exported in a *.raw format so as to be imported in PnP TerrainCreator.
  To be imported in PnP TerrainCreator, you should use the following parameters:
  - use Heighmap Import from RAW (PnPTC)
  - format: WORD (2 Byte)
  - factor: 0.005
  - offset: 40.0

* pnptc: project files for the PnP TerrainCreator editor (http://www.pnp-terraincreator.com/). This editor is used to paint the textures on the terrain, and place vegetation, grass and objects.
