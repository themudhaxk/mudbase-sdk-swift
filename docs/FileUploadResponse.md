# FileUploadResponse

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**success** | **Bool** | Whether the upload succeeded. | [optional] 
**message** | **String** |  | [optional] 
**file** | [**FileMetadata**](FileMetadata.md) |  | [optional] 
**files** | [FileMetadata] | Uploaded file metadata array. The server returns an array even for a single-file upload. Populate from the server files field; fall back to [file] when files is absent. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


