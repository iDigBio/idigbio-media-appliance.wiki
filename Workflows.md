# Workflows

The following are examples of workflows for publishing specimen-based biodiversity media by using the iDigBio Media Ingestion Appliance.

For more information on how to integrate the media appliance into your digitization workflow, contact data@idigbio.org.

## Upload Only

If the appliance is used to upload media and no other actions are taken, the media themselves are added to iDigBio storage at the URLs provided in the appliance output csv file.  However, the media will not be visible in the [iDigBio portal] (http://www.idigbio.org/portal/) since they are not linked to specimens.

## Upload and Link to Specimens via Audubon Core

If the appliance is used to upload media to iDigBio and the appliance output csv is used to link the media with specimens published in iDigBio, the media will be visible in the [iDigBio portal] (http://www.idigbio.org/portal/). This is the preferred approach for most people who do not have an existing workflow and would like to use the appliance to publish their media.

Using the capabilities of Audubon Core, the media metadata such as accessURI are linked to the related specimens and the combined info published as a single Darwin Core Archive (DwC-A).  The [Media Guidance]  (https://www.idigbio.org/wiki/index.php/Data_Ingestion_Guidance#Packaging_for_images_.2F_media_objects_-_identifiers) may contain helpful information on creating the Audubon Core fields.

## Symbiota

>Symbiota is a software package that is currently being used by many thematically, regionally, or taxonomically defined digitization efforts supported by the NSF ADBC program to publish, edit and maintain primary biodiversity data.
>
> Source: <cite>http://www.2014.botanyconference.org/engine/search/index.php?func=detail&aid=14</cite>


The following is a workflow that was developed to integrate the iDigBio Media Appliance into the imaging steps of the Symbiota digitization process.  The appliance is used to upload the media into Internet-accessible storage. The rest of the workflow performs the linking of the image to specimen data inside Symbiota itself.

http://symbiota.org/docs/idigbio-media-ingestion-application/

The Symbiota workflow is supported by the appropriate Symbiota portal manager and/or support team.

