---
title: GroupDocs.Parser.Options
second_title: GroupDocs.Parser for .NET API Reference
description: The namespace provides classes to specify additional options when parsing data from documents.
type: docs
weight: 50
url: /net/groupdocs.parser.options/
---

The namespace provides classes to specify additional options when parsing data from documents.

## Classes

| Class | Description |
| --- | --- |
| [AdjustmentFieldsOptions](./adjustmentfieldsoptions) | Provides the options which are used to generate the adjustment fields. |
| [BarcodeOptions](./barcodeoptions) | Provides the options which are used for barcode extraction. |
| [ContentOptions](./contentoptions) | Provides the options which are used for content extraction. |
| [CreatePageStream](./createpagestream) | Represents a method that returns a stream to write page preview data. |
| [DocumentInfo](./documentinfo) | Represents the document information. |
| [EmailConnection](./emailconnection) | Represents the email connection information. |
| [EmailEwsConnection](./emailewsconnection) | Represents the email connection information for EWS protocol. |
| [EmailImapConnection](./emailimapconnection) | Represents the email connection information for IMAP protocol. |
| [EmailPopConnection](./emailpopconnection) | Represents the email connection information for POP protocol. |
| [ExternalResourceHandler](./externalresourcehandler) | Provides a handler for external resources loading. |
| [ExternalResourceLoadingArgs](./externalresourceloadingargs) | Provides the data for [`OnLoading`](../groupdocs.parser.options/externalresourcehandler/onloading) method. |
| [Features](./features) | Represents the supported features list. Allows to obtain information which features are supported or not for the document. |
| [FeatureSupport](./featuresupport) | Represents support information for a specific product feature. |
| [FileInfo](./fileinfo) | Represents the file information. |
| [FileType](./filetype) | Represents the file type. Provides methods to obtain list of all file types supported by **GroupDocs.Parser**. |
| [FileTypeFeatureSupport](./filetypefeaturesupport) | Represents product feature support information for a specific file type. |
| [FormattedTextOptions](./formattedtextoptions) | Provides the options which are used for formatted text extraction. |
| [HighlightOptions](./highlightoptions) | Provides the options which are used to extract a highlight (a block of text aroud found text in search scenarios). |
| [ImageOptions](./imageoptions) | Provides the options which are used for image extraction. |
| [LoadOptions](./loadoptions) | Provides the options which are used to open a file. |
| [OcrConnectorBase](./ocrconnectorbase) | Provides the OCR functionality. |
| [OcrEventHandler](./ocreventhandler) | Provides a handler for OCR events. |
| [OcrOptions](./ocroptions) | Provides the options which are used for OCR Connector. |
| [PageAreaOptions](./pageareaoptions) | Provides the options which are used for page areas extraction. |
| [PageInfo](./pageinfo) | Represents the document page information. |
| [PagePreviewOptions](./pagepreviewoptions) | Provides the options which are used to generate the document page preview. |
| [PageRenderInfo](./pagerenderinfo) | Represents the information of how a page is rendered. |
| [PageTableAreaOptions](./pagetableareaoptions) | Provides the options which are used for page table areas extraction. |
| [PageTextAreaOptions](./pagetextareaoptions) | Provides the options which are used for page text areas extraction. |
| [ParseByTemplateOptions](./parsebytemplateoptions) | Provides the options which are used to parse by template. |
| [ParserSettings](./parsersettings) | Provides the settings which are used to customize data extraction. |
| [PreviewOptions](./previewoptions) | Provides options to sets requirements and stream delegates for preview generation. |
| [PreviewPageRender](./previewpagerender) | Represents a method which is called before a document page is rendered. |
| [ReleasePageStream](./releasepagestream) | Represents a method which releases the stream created by the [`CreatePageStream`](../groupdocs.parser.options/createpagestream) delegate. |
| [SearchOptions](./searchoptions) | Provides the options which are used for text search. |
| [TextDocumentInfo](./textdocumentinfo) | Represents the text document information. |
| [TextOptions](./textoptions) | Provides the options which are used for text extraction. |
| [WorksheetOptions](./worksheetoptions) | Provides the options which are used for the worksheet extraction. |
## Interfaces

| Interface | Description |
| --- | --- |
| [IDocumentInfo](./idocumentinfo) | Represents the document information. |
| [ILogger](./ilogger) | Defines the interface of a logger that is used for logging events and errors during data extraction. |
| [IResourceLoadingOptions](./iresourceloadingoptions) | Represents set of options to control how external resources will be loaded |
## Enumeration

| Enumeration | Description |
| --- | --- |
| [ContentFormat](./contentformat) | Defines a content extraction format. |
| [FileFormat](./fileformat) | Defines a type of the file. |
| [FileTypeDetectionMode](./filetypedetectionmode) | Defines a mode of the file type detection. |
| [FormatFamily](./formatfamily) | Groups file types into families for documentation and feature matrices. |
| [FormattedTextMode](./formattedtextmode) | Defines a formatted text mode. |
| [ImageFormat](./imageformat) | Defines a format of the image. |
| [Language](./language) | Defines the languages ​​used for optical character recognition (OCR). ISO 939-3 codes are used. |
| [PagePreviewFormat](./pagepreviewformat) | Represents supported preview formats. |
| [PreviewOptions.PreviewFormats](./previewoptions.previewformats) | Represents supported preview formats. |
| [ProductFeature](./productfeature) | Specifies GroupDocs.Parser product features that can be supported by a file type. |
| [QualityMode](./qualitymode) | Defines a level of the quality. |
| [SupportLevel](./supportlevel) | Specifies the feature support level. |

<!-- DO NOT EDIT: generated by xmldocmd for GroupDocs.Parser.dll -->
