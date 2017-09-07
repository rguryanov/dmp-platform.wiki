# Dmp.DbEngineLaucher

<table>
<tbody>
<tr>
<td><a href="#idatabaseservice">IDatabaseService</a></td>
<td><a href="#embededresourcefilesource">EmbededResourceFileSource</a></td>
</tr>
<tr>
<td><a href="#iinstallationsource">IInstallationSource</a></td>
<td><a href="#iinstallersource">IInstallerSource</a></td>
</tr>
<tr>
<td><a href="#allzipsourcesfromdirengineinstalationresolver">AllZipSourcesFromDirEngineInstalationResolver</a></td>
<td><a href="#remoteinstaller">RemoteInstaller</a></td>
</tr>
<tr>
<td><a href="#iengineinstalationresolver">IEngineInstalationResolver</a></td>
<td><a href="#iengineinstaller">IEngineInstaller</a></td>
</tr>
<tr>
<td><a href="#installationsource">InstallationSource</a></td>
<td><a href="#ilockmanager">ILockManager</a></td>
</tr>
<tr>
<td><a href="#mutexlockmanager">MutexLockManager</a></td>
<td><a href="#singleglobalinstance">SingleGlobalInstance</a></td>
</tr>
<tr>
<td><a href="#runtimeos">RuntimeOs</a></td>
<td><a href="#dbcreationsettings">DbCreationSettings</a></td>
</tr>
<tr>
<td><a href="#defaultcommandlinesfactory">DefaultCommandLinesFactory</a></td>
<td><a href="#iarchitectureresolver">IArchitectureResolver</a></td>
</tr>
<tr>
<td><a href="#icommandlinesfactory">ICommandLinesFactory</a></td>
<td><a href="#installationsettings">InstallationSettings</a></td>
</tr>
<tr>
<td><a href="#iosplatformresolver">IOsPlatformResolver</a></td>
<td><a href="#ipostgrelauncherresolver">IPostgreLauncherResolver</a></td>
</tr>
<tr>
<td><a href="#ipostgresqllauncher">IPostgresqlLauncher</a></td>
<td><a href="#ipostgresqllauncherserviceprovider">IPostgresqlLauncherServiceProvider</a></td>
</tr>
<tr>
<td><a href="#isettingsprovider">ISettingsProvider</a></td>
<td><a href="#osarchitectureresolver">OsArchitectureResolver</a></td>
</tr>
<tr>
<td><a href="#osplatformresolver">OsPlatformResolver</a></td>
<td><a href="#postgreenginestartupsettings">PostgreEngineStartupSettings</a></td>
</tr>
<tr>
<td><a href="#postgreserverstatus">PostgreServerStatus</a></td>
<td><a href="#postgresqldatabaseenginelauncher">PostgreSqlDataBaseEngineLauncher</a></td>
</tr>
<tr>
<td><a href="#postgresqllauncher">PostgresqlLauncher</a></td>
<td><a href="#runsettings">RunSettings</a></td>
</tr>
<tr>
<td><a href="#simplesettingsprovider">SimpleSettingsProvider</a></td>
<td><a href="#universalpostgresqllauncher">UniversalPostgresqlLauncher</a></td>
</tr>
<tr>
<td><a href="#universalresolver">UniversalResolver</a></td>
<td><a href="#sharpzipbaseexception">SharpZipBaseException</a></td>
</tr>
<tr>
<td><a href="#invalidheaderexception">InvalidHeaderException</a></td>
<td><a href="#progressmessagehandler">ProgressMessageHandler</a></td>
</tr>
<tr>
<td><a href="#tararchive">TarArchive</a></td>
<td><a href="#tarbuffer">TarBuffer</a></td>
</tr>
<tr>
<td><a href="#tarentry">TarEntry</a></td>
<td><a href="#tarexception">TarException</a></td>
</tr>
<tr>
<td><a href="#tarheader">TarHeader</a></td>
<td><a href="#tarinputstream">TarInputStream</a></td>
</tr>
<tr>
<td><a href="#entryfactoryadapter">EntryFactoryAdapter</a></td>
<td><a href="#ientryfactory">IEntryFactory</a></td>
</tr>
<tr>
<td><a href="#taroutputstream">TarOutputStream</a></td>
</tr>
</tbody>
</table>


## IDatabaseService

Database service

### StartAsync

start server (many intermediate operations which accessible in implementations)

### StopAsync

stop server (many intermediate operations which accessible in implementations)


## EmbededResourceFileSource

EmbededResource based install package stream source


## IInstallationSource

install package stream source


## IInstallerSource

engine installer source service provider and description


## AllZipSourcesFromDirEngineInstalationResolver

installator resolver based on saved locally packages dir must contain one or more file from list postgresql-9.5.5-1-linux-binaries.tar.gz - for x86 linux postgresql-9.5.5-1-linux-x64-binaries.tar.gz - for x64 linux postgresql-9.5.5-1-osx-binaries.zip - for x64 osx postgresql-9.5.5-1-windows-binaries.zip - for x86 windows postgresql-9.5.5-1-windows-x64-binaries.zip - for x64 windows


## RemoteInstaller

installer from remote source (download remote sources and install)


## IEngineInstalationResolver

resolver for engine installator

### GetIntaller(Dmp.DbEngineLaucher.RuntimeOs,Dmp.DbEngineLaucher.RuntimeArchitecture)

resolve engine installator


## IEngineInstaller

server binaries installer

### Install(dirPath)

Install database server engine in folder by path dirPath

| Name | Description |
| ---- | ----------- |
| dirPath | *System.String*<br>directory path (remote directories not supported) |


## InstallationSource

stream based install package stream source


## ILockManager

interface for system mutex based locking

### AcquireStartStopLock(enginePath, timeout)

Acquire start and stop server lock for server instalation with path enginePath

| Name | Description |
| ---- | ----------- |
| enginePath | *System.String*<br>server instalation path, use as key for locking |
| timeout | *System.Int32*<br>timeout in milliseconds, use -1 for infinity |

#### Returns




## MutexLockManager

lock manager based on mutex class

### AcquireStartStopLock(enginePath)

get lock on by path of instalation

| Name | Description |
| ---- | ----------- |
| enginePath | *System.String*<br>path for server instalation |

*System.TimeoutException:* can be thrown

#### Returns

IDisposable


## SingleGlobalInstance

single instance based on mutex can throw TimeoutException


## RuntimeOs

Supported operating systems.

### Linux

Linux operating systems.

### OSX

Unknown operating system.

### Windows

Versions of Windows.

### Dmp.DbEngineLaucher.Utils.StartAndWaitForExitAsync(process, waitTimeout)

Waits asynchronously for the process to exit.

| Name | Description |
| ---- | ----------- |
| process | *System.Diagnostics.Process*<br>The process to wait for cancellation. |
| waitTimeout | *System.Int32*<br> |

#### Returns

A Task representing waiting for the process to end.

### Dmp.DbEngineLaucher.Utils.StartAndWaitForExitAsync(process, cancellationToken)

Waits asynchronously for the process to exit.

| Name | Description |
| ---- | ----------- |
| process | *System.Diagnostics.Process*<br>The process to wait for cancellation. |
| cancellationToken | *System.Threading.CancellationToken*<br>A cancellation token. If invoked, the task will return immediately as canceled. |

#### Returns

A Task representing waiting for the process to end.

### Dmp.DbEngineLaucher.Utils.StartAndWaitForExitAsync(process, waitTimeout)

Waits asynchronously for the process to exit.

| Name | Description |
| ---- | ----------- |
| process | *System.Diagnostics.Process*<br>The process to wait for cancellation. |
| waitTimeout | *System.TimeSpan*<br> |

#### Returns

A Task representing waiting for the process to end.


## DbCreationSettings

setting for db cluster creation

### Encoding

db encoding

### Locale

Locale

### Password

password

### UserName

username


## DefaultCommandLinesFactory

<a href="#icommandlinesfactory">ICommandLinesFactory</a>


## IArchitectureResolver

resolver of system architecture

### GetRuntimeArchitecture

resolve system architecture


## ICommandLinesFactory

factory for cmd commands for pg_ctl and initdb utils


## InstallationSettings

installation settings engine binaries location and cluster data directory


## IOsPlatformResolver

resolver of system os

### GetOsPlatform

resolve system os


## IPostgreLauncherResolver

postgresql launcher resolver

### GetLauncher(Dmp.NpgsqlEngineLaucher.ISettingsProvider,Dmp.NpgsqlEngineLaucher.IPostgresqlLauncherServiceProvider,Dmp.DbEngineLaucher.RuntimeOs,Dmp.DbEngineLaucher.RuntimeArchitecture)

resolve launcher implementation for os and architecture


## IPostgresqlLauncher

postgresql server launcher contract

### GetStatusAsync

get postgresql status

### InitDbAsync

init db cluster

### StartEngineAsync

start server

### StopEngineAsync

stop server


## IPostgresqlLauncherServiceProvider

service provider for luncher implementations


## ISettingsProvider

settings provider for launcher implementations

### EngineConstants

Engine Constants - default timeouts and relative paths

### InstallSettings

installation settings engine binaries location and cluster data directory

### RunSettings

run and stop server settings (for cmd configurations and actions on errors/timeouts)

### StartupSettings

settings for server start (host and port and initdb params)


## OsArchitectureResolver

<a href="#iarchitectureresolver">IArchitectureResolver</a>


## OsPlatformResolver

<a href="#iosplatformresolver">IOsPlatformResolver</a>


## PostgreEngineStartupSettings

settings for server start

### ExternalServer

set true if you use sql engine already installed and running

### PostgreDbSettings

setting for db cluster creation

### ServerAddressSettings

setting for server host and port


## PostgreServerStatus

Status of current PostgreServer process and instalation

### EngineIsInstalled

engine installed

### EngineProcessStarted

server process started

### HasMastertDb

has master db

### IsValidEngineInstallation

instalation is valid (check if folders has all needed files)


## PostgreSqlDataBaseEngineLauncher

npg sql server database service use for start, stop initdb of postgresql engine

### StartAsync

start server (tring install server binaries, if no was founded)

### StopAsync

stop server


## PostgresqlLauncher

base class for postgresql launchers

### CleanPgTblspc

clean table space

### GetEngineStateAsync

check if engine already started using pg_ctl util

### GetStatusAsync

get status of postgres.

#### Returns



### InitDbAsync

init db cluster for postgresql server using initdb util

### StartEngineAsync

start postgresql server using pg_ctl util

### StopEngineAsync

stop postgresql server using pg_ctl util


## RunSettings

run and stop server settings (for cmd configurations and actions on errors/timeouts)

### Dmp.NpgsqlEngineLaucher.ServerArrdessSettings.Port

port

### Dmp.NpgsqlEngineLaucher.ServerArrdessSettings.Server

server adress (localhost)


## SimpleSettingsProvider

<a href="#isettingsprovider">ISettingsProvider</a>

### EngineConstants

<a href="#isettingsprovider">ISettingsProvider</a>

### InstallSettings

<a href="#isettingsprovider">ISettingsProvider</a>

### RunSettings

<a href="#isettingsprovider">ISettingsProvider</a>

### StartupSettings

<a href="#isettingsprovider">ISettingsProvider</a>


## UniversalPostgresqlLauncher

postgresql server launcher


## UniversalResolver

<a href="#ipostgrelauncherresolver">IPostgreLauncherResolver</a>


## SharpZipBaseException

SharpZipBaseException is the base exception class for SharpZipLib. All library exceptions are derived from this.

#### Remarks

NOTE: Not all exceptions thrown will be derived from this class. A variety of other exceptions are possible for example <a href="#system.argumentnullexception">System.ArgumentNullException</a>

### Constructor

Initializes a new instance of the SharpZipBaseException class.

### Constructor(message, innerException)

Initializes a new instance of the SharpZipBaseException class with a specified error message and a reference to the inner exception that is the cause of this exception.

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>A message describing the exception. |
| innerException | *System.Exception*<br>The inner exception |

### Constructor(message)

Initializes a new instance of the SharpZipBaseException class with a specified error message.

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>A message describing the exception. |


## InvalidHeaderException

This exception is used to indicate that there is a problem with a TAR archive header.

### Constructor

Initialise a new instance of the InvalidHeaderException class.

### Constructor(message, exception)

Initialise a new instance of InvalidHeaderException

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>Message describing the problem. |
| exception | *System.Exception*<br>The exception that is the cause of the current exception. |

### Constructor(message)

Initialises a new instance of the InvalidHeaderException class with a specified message.

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>Message describing the exception cause. |


## ProgressMessageHandler

Used to advise clients of 'events' while processing archives


## TarArchive

The TarArchive class implements the concept of a 'Tape Archive'. A tar archive is a series of entries, each of which represents a file system object. Each entry in the archive consists of a header block followed by 0 or more data blocks. Directory entries consist only of the header block, and are followed by entries for the directory's contents. File entries consist of a header followed by the number of blocks needed to contain the file's contents. All entries are written on block boundaries. Blocks are 512 bytes long. TarArchives are instantiated in either read or write mode, based upon whether they are instantiated with an InputStream or an OutputStream. Once instantiated TarArchives read/write mode can not be changed. There is currently no support for random access to tar archives. However, it seems that subclassing TarArchive, and using the TarBuffer.CurrentRecord and TarBuffer.CurrentBlock properties, this would be rather trivial.

### Constructor

Constructor for a default <a href="#tararchive">TarArchive</a>.

### Constructor(stream)

Initalise a TarArchive for input.

| Name | Description |
| ---- | ----------- |
| stream | *ICSharpCode.SharpZipLib.Tar.TarInputStream*<br>The <a href="#tarinputstream">TarInputStream</a> to use for input. |

### Constructor(stream)

Initialise a TarArchive for output.

| Name | Description |
| ---- | ----------- |
| stream | *ICSharpCode.SharpZipLib.Tar.TarOutputStream*<br>The <a href="#taroutputstream">TarOutputStream</a> to use for output. |

### ApplyUserInfoOverrides

Get or set a value indicating if overrides defined by <a href="#tararchive.setuserinfo(system.int32,system.string,system.int32,system.string)">TarArchive.SetUserInfo(System.Int32,System.String,System.Int32,System.String)</a> should be applied.

#### Remarks

If overrides are not applied then the values as set in each header will be used.

### AsciiTranslate

Get/set the ascii file translation flag. If ascii file translation is true, then the file is checked to see if it a binary file or not. If the flag is true and the test indicates it is ascii text file, it will be translated. The translation converts the local operating system's concept of line ends into the UNIX line end, '\n', which is the defacto standard for a TAR archive. This makes text files compatible with UNIX.

### Close

Closes the archive and releases any associated resources.

### CloseArchive

Close the archive.

### CreateInputTarArchive(inputStream, blockFactor)

Create TarArchive for reading setting block factor

| Name | Description |
| ---- | ----------- |
| inputStream | *System.IO.Stream*<br>A stream containing the tar archive contents |
| blockFactor | *System.Int32*<br>The blocking factor to apply |

#### Returns

Returns a <a href="#tararchive">TarArchive</a> suitable for reading.

### CreateInputTarArchive(inputStream)

The InputStream based constructors create a TarArchive for the purposes of extracting or listing a tar archive. Thus, use these constructors when you wish to extract files from or list the contents of an existing tar archive.

| Name | Description |
| ---- | ----------- |
| inputStream | *System.IO.Stream*<br>The stream to retrieve archive data from. |

#### Returns

Returns a new <a href="#tararchive">TarArchive</a> suitable for reading from.

### CreateOutputTarArchive(outputStream, blockFactor)

Create a <a href="#tararchive">TarArchive</a> for writing.

| Name | Description |
| ---- | ----------- |
| outputStream | *System.IO.Stream*<br>The stream to write to |
| blockFactor | *System.Int32*<br>The blocking factor to use for buffering. |

#### Returns

Returns a <a href="#tararchive">TarArchive</a> suitable for writing.

### CreateOutputTarArchive(outputStream)

Create a TarArchive for writing to, using the default blocking factor

| Name | Description |
| ---- | ----------- |
| outputStream | *System.IO.Stream*<br>The <a href="#system.io.stream">System.IO.Stream</a> to write to |

#### Returns

Returns a <a href="#tararchive">TarArchive</a> suitable for writing.

### Dispose

Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.

### Dispose(disposing)

Releases the unmanaged resources used by the FileStream and optionally releases the managed resources.

| Name | Description |
| ---- | ----------- |
| disposing | *System.Boolean*<br>true to release both managed and unmanaged resources; false to release only unmanaged resources. |

### ExtractContents(destinationDirectory)

Perform the "extract" command and extract the contents of the archive.

| Name | Description |
| ---- | ----------- |
| destinationDirectory | *System.String*<br>The destination directory into which to extract. |

### ExtractEntry(destDir, entry)

Extract an entry from the archive. This method assumes that the tarIn stream has been properly set with a call to GetNextEntry().

| Name | Description |
| ---- | ----------- |
| destDir | *System.String*<br>The destination directory into which to extract. |
| entry | *ICSharpCode.SharpZipLib.Tar.TarEntry*<br>The TarEntry returned by tarIn.GetNextEntry(). |

### Finalize

Ensures that resources are freed and other cleanup operations are performed when the garbage collector reclaims the <a href="#tararchive">TarArchive</a>.

### GroupId

Get the archive group id. See <a href="#tararchive.applyuserinfooverrides">TarArchive.ApplyUserInfoOverrides</a> for detail on how to allow setting values on a per entry basis.

#### Returns

The current group id.

### GroupName

Get the archive group name. See <a href="#tararchive.applyuserinfooverrides">TarArchive.ApplyUserInfoOverrides</a> for detail on how to allow setting values on a per entry basis.

#### Returns

The current group name.

### IsStreamOwner

Sets the IsStreamOwner property on the underlying stream. Set this to false to prevent the Close of the TarArchive from closing the stream.

### ListContents

Perform the "list" command for the archive contents. NOTE That this method uses the <a href="#tararchive.progressmessageevent">TarArchive.ProgressMessageEvent</a> to actually list the contents. If the progress display event is not set, nothing will be listed!

### OnProgressMessageEvent(entry, message)

Raises the ProgressMessage event

| Name | Description |
| ---- | ----------- |
| entry | *ICSharpCode.SharpZipLib.Tar.TarEntry*<br>The <a href="#tarentry">TarEntry</a> for this event |
| message | *System.String*<br>message for this event. Null is no message |

### PathPrefix

PathPrefix is added to entry names as they are written if the value is not null. A slash character is appended after PathPrefix

### ProgressMessageEvent

Client hook allowing detailed information to be reported during processing

### RecordSize

Get the archive's record size. Tar archives are composed of a series of RECORDS each containing a number of BLOCKS. This allowed tar archives to match the IO characteristics of the physical device being used. Archives are expected to be properly "blocked".

#### Returns

The record size this archive is using.

### RootPath

RootPath is removed from entry names if it is found at the beginning of the name.

### SetAsciiTranslation(translateAsciiFiles)

Set the ascii file translation flag.

| Name | Description |
| ---- | ----------- |
| translateAsciiFiles | *System.Boolean*<br>If true, translate ascii text files. |

### SetKeepOldFiles(keepExistingFiles)

Set the flag that determines whether existing files are kept, or overwritten during extraction.

| Name | Description |
| ---- | ----------- |
| keepExistingFiles | *System.Boolean*<br>If true, do not overwrite existing files. |

### SetUserInfo(userId, userName, groupId, groupName)

Set user and group information that will be used to fill in the tar archive's entry headers. This information is based on that available for the linux operating system, which is not always available on other operating systems. TarArchive allows the programmer to specify values to be used in their place. <a href="#tararchive.applyuserinfooverrides">TarArchive.ApplyUserInfoOverrides</a> is set to true by this call.

| Name | Description |
| ---- | ----------- |
| userId | *System.Int32*<br>The user id to use in the headers. |
| userName | *System.String*<br>The user name to use in the headers. |
| groupId | *System.Int32*<br>The group id to use in the headers. |
| groupName | *System.String*<br>The group name to use in the headers. |

### UserId

Get the archive user id. See <a href="#tararchive.applyuserinfooverrides">TarArchive.ApplyUserInfoOverrides</a> for detail on how to allow setting values on a per entry basis.

#### Returns

The current user id.

### UserName

Get the archive user name. See <a href="#tararchive.applyuserinfooverrides">TarArchive.ApplyUserInfoOverrides</a> for detail on how to allow setting values on a per entry basis.

#### Returns

The current user name.

### WriteEntry(sourceEntry, recurse)

Write an entry to the archive. This method will call the putNextEntry and then write the contents of the entry, and finally call closeEntry() for entries that are files. For directories, it will call putNextEntry(), and then, if the recurse flag is true, process each entry that is a child of the directory.

| Name | Description |
| ---- | ----------- |
| sourceEntry | *ICSharpCode.SharpZipLib.Tar.TarEntry*<br>The TarEntry representing the entry to write to the archive. |
| recurse | *System.Boolean*<br>If true, process the children of directory entries. |

### WriteEntryCore(sourceEntry, recurse)

Write an entry to the archive. This method will call the putNextEntry and then write the contents of the entry, and finally call closeEntry() for entries that are files. For directories, it will call putNextEntry(), and then, if the recurse flag is true, process each entry that is a child of the directory.

| Name | Description |
| ---- | ----------- |
| sourceEntry | *ICSharpCode.SharpZipLib.Tar.TarEntry*<br>The TarEntry representing the entry to write to the archive. |
| recurse | *System.Boolean*<br>If true, process the children of directory entries. |


## TarBuffer

The TarBuffer class implements the tar archive concept of a buffered input stream. This concept goes back to the days of blocked tape drives and special io devices. In the C# universe, the only real function that this class performs is to ensure that files have the correct "record" size, or other tars will complain. 

### Constructor

Construct a default TarBuffer

### BlockFactor

Get the Blocking factor for the buffer

#### Value

This is the number of blocks in each record.

### BlockSize

The size of a block in a tar archive in bytes.

#### Remarks

This is 512 bytes.

### Close

Close the TarBuffer. If this is an output buffer, also flush the current block before closing.

### CreateInputTarBuffer(inputStream, blockFactor)

Construct TarBuffer for reading inputStream setting BlockFactor

| Name | Description |
| ---- | ----------- |
| inputStream | *System.IO.Stream*<br>Stream to buffer |
| blockFactor | *System.Int32*<br>Blocking factor to apply |

#### Returns

A new <a href="#tarbuffer">TarBuffer</a> suitable for input.

### CreateInputTarBuffer(inputStream)

Create TarBuffer for reading with default BlockFactor

| Name | Description |
| ---- | ----------- |
| inputStream | *System.IO.Stream*<br>Stream to buffer |

#### Returns

A new <a href="#tarbuffer">TarBuffer</a> suitable for input.

### CreateOutputTarBuffer(outputStream, blockFactor)

Construct TarBuffer for writing Tar output to streams.

| Name | Description |
| ---- | ----------- |
| outputStream | *System.IO.Stream*<br>Output stream to write to. |
| blockFactor | *System.Int32*<br>Blocking factor to apply |

#### Returns

A new <a href="#tarbuffer">TarBuffer</a> suitable for output.

### CreateOutputTarBuffer(outputStream)

Construct TarBuffer for writing with default BlockFactor

| Name | Description |
| ---- | ----------- |
| outputStream | *System.IO.Stream*<br>output stream for buffer |

#### Returns

A new <a href="#tarbuffer">TarBuffer</a> suitable for output.

### CurrentBlock

Get the current block number, within the current record, zero based.

#### Remarks

Block numbers are zero based values

#### See also

- <a href="#tarbuffer.recordsize">TarBuffer.RecordSize</a>

### CurrentRecord

Get the current record number.

#### Returns

The current zero based record number.

### DefaultBlockFactor

The number of blocks in a default record.

#### Remarks

The default value is 20 blocks per record.

### DefaultRecordSize

The size in bytes of a default record.

#### Remarks

The default size is 10KB.

### GetBlockFactor

Get the TAR Buffer's block factor

#### Returns

The block factor; the number of blocks per record.

### GetCurrentBlockNum

Get the current block number, within the current record, zero based.

#### Returns

The current zero based block number.

#### Remarks

The absolute block number = (<a href="#tarbuffer.getcurrentrecordnum">TarBuffer.GetCurrentRecordNum</a> * <a href="#tarbuffer.blockfactor">TarBuffer.BlockFactor</a>) + <a href="#tarbuffer.getcurrentblocknum">TarBuffer.GetCurrentBlockNum</a>.

### GetCurrentRecordNum

Get the current record number.

#### Returns

The current zero based record number.

### GetRecordSize

Get the TAR Buffer's record size.

#### Returns

The record size in bytes. This is equal to the <a href="#tarbuffer.blockfactor">TarBuffer.BlockFactor</a> multiplied by the <a href="#tarbuffer.blocksize">TarBuffer.BlockSize</a>

### Initialize(System.Int32)

Initialization common to all constructors.

### IsEndOfArchiveBlock(block)

Determine if an archive block indicates the End of an Archive has been reached. End of archive is indicated by a block that consists entirely of null bytes. All remaining blocks for the record should also be null's However some older tars only do a couple of null blocks (Old GNU tar for one) and also partial records

| Name | Description |
| ---- | ----------- |
| block | *System.Byte[]*<br>The data block to check. |

#### Returns

Returns true if the block is an EOF block; false otherwise.

### IsEOFBlock(block)

Determine if an archive block indicates End of Archive. End of archive is indicated by a block that consists entirely of null bytes. All remaining blocks for the record should also be null's However some older tars only do a couple of null blocks (Old GNU tar for one) and also partial records

| Name | Description |
| ---- | ----------- |
| block | *System.Byte[]*<br>The data block to check. |

#### Returns

Returns true if the block is an EOF block; false otherwise.

### IsStreamOwner

Get/set flag indicating ownership of the underlying stream. When the flag is true <a href="#tarbuffer.close">TarBuffer.Close</a> will close the underlying stream also.

### ReadBlock

Read a block from the input stream.

#### Returns

The block of data read.

### ReadRecord

Read a record from data stream.

#### Returns

false if End-Of-File, else true.

### RecordSize

Get the record size for this buffer

#### Value

The record size in bytes. This is equal to the <a href="#tarbuffer.blockfactor">TarBuffer.BlockFactor</a> multiplied by the <a href="#tarbuffer.blocksize">TarBuffer.BlockSize</a>

### SkipBlock

Skip over a block on the input stream.

### WriteBlock(buffer, offset)

Write an archive record to the archive, where the record may be inside of a larger array buffer. The buffer must be "offset plus record size" long.

| Name | Description |
| ---- | ----------- |
| buffer | *System.Byte[]*<br>The buffer containing the record data to write. |
| offset | *System.Int32*<br>The offset of the record data within buffer. |

### WriteBlock(block)

Write a block of data to the archive.

| Name | Description |
| ---- | ----------- |
| block | *System.Byte[]*<br>The data to write to the archive. |

### WriteFinalRecord

WriteFinalRecord writes the current record buffer to output any unwritten data is present.

#### Remarks

Any trailing bytes are set to zero which is by definition correct behaviour for the end of a tar stream.

### WriteRecord

Write a TarBuffer record to the archive.


## TarEntry

This class represents an entry in a Tar archive. It consists of the entry's header, as well as the entry's File. Entries can be instantiated in one of three ways, depending on how they are to be used. <a href="#tarentry.tarheader">TarEntry.TarHeader</a>

### Constructor

Initialise a default instance of <a href="#tarentry">TarEntry</a>.

### Constructor(header)

Construct a TarEntry using the header provided

| Name | Description |
| ---- | ----------- |
| header | *ICSharpCode.SharpZipLib.Tar.TarHeader*<br>Header details for entry |

### Constructor(headerBuffer)

Construct an entry from an archive's header bytes. File is set to null.

| Name | Description |
| ---- | ----------- |
| headerBuffer | *System.Byte[]*<br>The header bytes from a tar archive entry. |

### AdjustEntryName(buffer, newName)

Convenience method that will modify an entry's name directly in place in an entry header buffer byte array.

| Name | Description |
| ---- | ----------- |
| buffer | *System.Byte[]*<br>The buffer containing the entry header to modify. |
| newName | *System.String*<br>The new name to place into the header buffer. |

### Clone

Clone this tar entry.

#### Returns

Returns a clone of this entry.

### CreateEntryFromFile(fileName)

Construct an entry for a file. File is set to file, and the header is constructed from information from the file.

| Name | Description |
| ---- | ----------- |
| fileName | *System.String*<br>The file name that the entry represents. |

#### Returns

Returns the newly created <a href="#tarentry">TarEntry</a>

### CreateTarEntry(name)

Construct an entry with only a name. This allows the programmer to construct the entry's header "by hand".

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name to use for the entry |

#### Returns

Returns the newly created <a href="#tarentry">TarEntry</a>

### Equals(obj)

Determine if the two entries are equal. Equality is determined by the header names being equal.

| Name | Description |
| ---- | ----------- |
| obj | *System.Object*<br>The <a href="#system.object">System.Object</a> to compare with the current Object. |

#### Returns

True if the entries are equal; false if not.

### file

The name of the file this entry represents or null if the entry is not based on a file.

### File

Get this entry's file.

#### Returns

This entry's file.

### GetDirectoryEntries

Get entries for all files present in this entries directory. If this entry doesnt represent a directory zero entries are returned.

#### Returns

An array of TarEntry's for this entry's children.

### GetFileTarHeader(header, file)

Fill in a TarHeader with information from a File.

| Name | Description |
| ---- | ----------- |
| header | *ICSharpCode.SharpZipLib.Tar.TarHeader*<br>The TarHeader to fill in. |
| file | *System.String*<br>The file from which to get the header information. |

### GetHashCode

Derive a Hash value for the current <a href="#system.object">System.Object</a>

#### Returns

A Hash code for the current <a href="#system.object">System.Object</a>

### GroupId

Get/set this entry's group id.

### GroupName

Get/set this entry's group name.

### header

The entry's header information.

### IsDescendent(toTest)

Determine if the given entry is a descendant of this entry. Descendancy is determined by the name of the descendant starting with this entry's name.

| Name | Description |
| ---- | ----------- |
| toTest | *ICSharpCode.SharpZipLib.Tar.TarEntry*<br>Entry to be checked as a descendent of this. |

#### Returns

True if entry is a descendant of this.

### IsDirectory

Return true if this entry represents a directory, false otherwise

#### Returns

True if this entry is a directory.

### ModTime

Get/Set the modification time for this entry

### Name

Get/Set this entry's name.

### NameTarHeader(header, name)

Fill in a TarHeader given only the entry's name.

| Name | Description |
| ---- | ----------- |
| header | *ICSharpCode.SharpZipLib.Tar.TarHeader*<br>The TarHeader to fill in. |
| name | *System.String*<br>The tar entry name. |

### SetIds(userId, groupId)

Convenience method to set this entry's group and user ids.

| Name | Description |
| ---- | ----------- |
| userId | *System.Int32*<br>This entry's new user id. |
| groupId | *System.Int32*<br>This entry's new group id. |

### SetNames(userName, groupName)

Convenience method to set this entry's group and user names.

| Name | Description |
| ---- | ----------- |
| userName | *System.String*<br>This entry's new user name. |
| groupName | *System.String*<br>This entry's new group name. |

### Size

Get/set this entry's recorded file size.

### TarHeader

Get this entry's header.

#### Returns

This entry's TarHeader.

### UserId

Get/set this entry's user id.

### UserName

Get/set this entry's user name.

### WriteEntryHeader(outBuffer)

Write an entry's header information to a header buffer.

| Name | Description |
| ---- | ----------- |
| outBuffer | *System.Byte[]*<br>The tar entry header buffer to fill in. |


## TarException

TarException represents exceptions specific to Tar classes and code.

### Constructor

Initialise a new instance of <a href="#tarexception">TarException</a>.

### Constructor(message, innerException)

Initialise a new instance of <a href="#tarexception">TarException</a>.

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>A <a href="#system.string">System.String</a> that describes the error. |
| innerException | *System.Exception*<br>The <a href="#system.exception">System.Exception</a> that caused this exception. |

### Constructor(message)

Initialise a new instance of <a href="#tarexception">TarException</a> with its message string.

| Name | Description |
| ---- | ----------- |
| message | *System.String*<br>A <a href="#system.string">System.String</a> that describes the error. |


## TarHeader

This class encapsulates the Tar Entry Header used in Tar Archives. The class also holds a number of tar constants, used mostly in headers.

#### Remarks

The tar format and its POSIX successor PAX have a long history which makes for compatability issues when creating and reading files. This is further complicated by a large number of programs with variations on formats One common issue is the handling of names longer than 100 characters. GNU style long names are currently supported. This is the ustar (Posix 1003.1) header. struct header { char t_name[100]; // 0 Filename char t_mode[8]; // 100 Permissions char t_uid[8]; // 108 Numerical User ID char t_gid[8]; // 116 Numerical Group ID char t_size[12]; // 124 Filesize char t_mtime[12]; // 136 st_mtime char t_chksum[8]; // 148 Checksum char t_typeflag; // 156 Type of File char t_linkname[100]; // 157 Target of Links char t_magic[6]; // 257 "ustar" or other... char t_version[2]; // 263 Version fixed to 00 char t_uname[32]; // 265 User Name char t_gname[32]; // 297 Group Name char t_devmajor[8]; // 329 Major for devices char t_devminor[8]; // 337 Minor for devices char t_prefix[155]; // 345 Prefix for t_name char t_mfill[12]; // 500 Filler up to 512 };

### Constructor

Initialise a default TarHeader instance

### Checksum

Get the entry's checksum. This is only valid/updated after writing or reading an entry.

### CHKSUMLEN

The length of the checksum field in a header buffer.

### CHKSUMOFS

Offset of checksum in a header buffer.

### Clone

Create a new <a href="#tarheader">TarHeader</a> that is a copy of the current instance.

#### Returns

A new <a href="#system.object">System.Object</a> that is a copy of the current instance.

### ComputeCheckSum(buffer)

Compute the checksum for a tar entry header. The checksum field must be all spaces prior to this happening

| Name | Description |
| ---- | ----------- |
| buffer | *System.Byte[]*<br>The tar entry's header buffer. |

#### Returns

The computed checksum.

### DEVLEN

The length of the devices field in a header buffer.

### DevMajor

Get/set the entry's major device number.

### DevMinor

Get/set the entry's minor device number.

### Equals(obj)

Determines if this instance is equal to the specified object.

| Name | Description |
| ---- | ----------- |
| obj | *System.Object*<br>The object to compare with. |

#### Returns

true if the objects are equal, false otherwise.

### GetAsciiBytes(toAdd, nameOffset, buffer, bufferOffset, length)

Add a string to a buffer as a collection of ascii bytes.

| Name | Description |
| ---- | ----------- |
| toAdd | *System.String*<br>The string to add |
| nameOffset | *System.Int32*<br>The offset of the first character to add. |
| buffer | *System.Byte[]*<br>The buffer to add to. |
| bufferOffset | *System.Int32*<br>The offset to start adding at. |
| length | *System.Int32*<br>The number of ascii characters to add. |

#### Returns

The next free index in the buffer.

### GetBinaryOrOctalBytes(value, buffer, offset, length)

Put an octal or binary representation of a value into a buffer

| Name | Description |
| ---- | ----------- |
| value | *System.Int64*<br>Value to be convert to octal |
| buffer | *System.Byte[]*<br>The buffer to update |
| offset | *System.Int32*<br>The offset into the buffer to store the value |
| length | *System.Int32*<br>The length of the octal string. Must be 12. |

#### Returns

Index of next byte

### GetCheckSumOctalBytes(value, buffer, offset, length)

Add the checksum integer to header buffer.

| Name | Description |
| ---- | ----------- |
| value | *System.Int64*<br> |
| buffer | *System.Byte[]*<br>The header buffer to set the checksum for |
| offset | *System.Int32*<br>The offset into the buffer for the checksum |
| length | *System.Int32*<br>The number of header bytes to update. It's formatted differently from the other fields: it has 6 digits, a null, then a space -- rather than digits, a space, then a null. The final space is already there, from checksumming |

#### Returns

The modified buffer offset

### GetHashCode

Get a hash code for the current object.

#### Returns

A hash code for the current object.

### GetName

Get the name of this entry.

#### Returns

The entry's name.

### GetNameBytes(name, buffer, offset, length)

Add an entry name to the buffer

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name to add |
| buffer | *System.Byte[]*<br>The buffer to add to |
| offset | *System.Int32*<br>The offset into the buffer from which to start adding |
| length | *System.Int32*<br>The number of header bytes to add |

#### Returns

The index of the next free byte in the buffer

### GetNameBytes(name, nameOffset, buffer, bufferOffset, length)

Add name to the buffer as a collection of bytes

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name to add |
| nameOffset | *System.Int32*<br>The offset of the first character |
| buffer | *System.Byte[]*<br>The buffer to add to |
| bufferOffset | *System.Int32*<br>The index of the first byte to add |
| length | *System.Int32*<br>The number of characters/bytes to add |

#### Returns

The next free index in the buffer

### GetNameBytes(name, buffer, offset, length)

Add an entry name to the buffer

| Name | Description |
| ---- | ----------- |
| name | *System.Text.StringBuilder*<br>The name to add |
| buffer | *System.Byte[]*<br>The buffer to add to |
| offset | *System.Int32*<br>The offset into the buffer from which to start adding |
| length | *System.Int32*<br>The number of header bytes to add |

#### Returns

The index of the next free byte in the buffer

### GetNameBytes(name, nameOffset, buffer, bufferOffset, length)

Add name to the buffer as a collection of bytes

| Name | Description |
| ---- | ----------- |
| name | *System.Text.StringBuilder*<br>The name to add |
| nameOffset | *System.Int32*<br>The offset of the first character |
| buffer | *System.Byte[]*<br>The buffer to add to |
| bufferOffset | *System.Int32*<br>The index of the first byte to add |
| length | *System.Int32*<br>The number of characters/bytes to add |

#### Returns

The next free index in the buffer

### GetOctalBytes(value, buffer, offset, length)

Put an octal representation of a value into a buffer

| Name | Description |
| ---- | ----------- |
| value | *System.Int64*<br>the value to be converted to octal |
| buffer | *System.Byte[]*<br>buffer to store the octal string |
| offset | *System.Int32*<br>The offset into the buffer where the value starts |
| length | *System.Int32*<br>The length of the octal string to create |

#### Returns

The offset of the character next byte after the octal string

### GIDLEN

The length of the group id field in a header buffer.

### GNAMELEN

The length of the group name field in a header buffer.

### GNU_TMAGIC

The magic tag representing an old GNU tar archive where version is included in magic and overwrites it

### GroupId

Get/set the entry's group id.

#### Remarks

This is only directly relevant to linux/unix systems. The default value is zero.

### GroupName

Get/set the entry's group name.

#### Remarks

This is only directly relevant to unix systems.

### IsChecksumValid

Get value of true if the header checksum is valid, false otherwise.

### LF_ACL

Solaris access control list file type

### LF_BLK

Block device file type.

### LF_CHR

Character device file type.

### LF_CONTIG

Contiguous file type.

### LF_DIR

Directory file type.

### LF_EXTATTR

Solaris Extended Attribute File

### LF_FIFO

FIFO (pipe) file type.

### LF_GHDR

Posix.1 2001 global extended header

### LF_GNU_DUMPDIR

GNU dir dump file type This is a dir entry that contains the names of files that were in the dir at the time the dump was made

### LF_GNU_LONGLINK

Identifies the next file on the tape as having a long link name

### LF_GNU_LONGNAME

Identifies the next file on the tape as having a long name

### LF_GNU_MULTIVOL

Continuation of a file that began on another volume

### LF_GNU_NAMES

For storing filenames that dont fit in the main header (old GNU)

### LF_GNU_SPARSE

GNU Sparse file

### LF_GNU_VOLHDR

GNU Tape/volume header ignore on extraction

### LF_LINK

Link file type.

### LF_META

Inode (metadata only) no file content

### LF_NORMAL

Normal file type.

### LF_OLDNORM

The "old way" of indicating a normal file.

### LF_SYMLINK

Symbolic link file type.

### LF_XHDR

Posix.1 2001 extended header

### LinkName

The entry's link name.

*System.ArgumentNullException:* Thrown when attempting to set LinkName to null.

### Magic

Get/set the entry's magic tag.

*System.ArgumentNullException:* Thrown when attempting to set Magic to null.

### MAGICLEN

The length of the magic field in a header buffer.

### MakeCheckSum(buffer)

Make a checksum for a tar entry ignoring the checksum contents.

| Name | Description |
| ---- | ----------- |
| buffer | *System.Byte[]*<br>The tar entry's header buffer. |

#### Returns

The checksum for the buffer

### Mode

Get/set the entry's Unix style permission mode.

### MODELEN

The length of the mode field in a header buffer.

### ModTime

Get/set the entry's modification time.

#### Remarks

The modification time is only accurate to within a second.

*System.ArgumentOutOfRangeException:* Thrown when setting the date time to less than 1/1/1970.

### MODTIMELEN

The length of the modification time field in a header buffer.

### Name

Get/set the name for this tar entry.

*System.ArgumentNullException:* Thrown when attempting to set the property to null.

### NAMELEN

The length of the name field in a header buffer.

### ParseBuffer(header)

Parse TarHeader information from a header buffer.

| Name | Description |
| ---- | ----------- |
| header | *System.Byte[]*<br>The tar entry header buffer to get information from. |

### ParseName(header, offset, length)

Parse a name from a header buffer.

| Name | Description |
| ---- | ----------- |
| header | *System.Byte[]*<br>The header buffer from which to parse. |
| offset | *System.Int32*<br>The offset into the buffer from which to parse. |
| length | *System.Int32*<br>The number of header bytes to parse. |

#### Returns

The name parsed.

### ParseOctal(header, offset, length)

Parse an octal string from a header buffer.

| Name | Description |
| ---- | ----------- |
| header | *System.Byte[]*<br>The header buffer from which to parse. |
| offset | *System.Int32*<br>The offset into the buffer from which to parse. |
| length | *System.Int32*<br>The number of header bytes to parse. |

#### Returns

The long equivalent of the octal string.

### PREFIXLEN

The length of the name prefix field in a header buffer.

### SetValueDefaults(userId, userName, groupId, groupName)

Set defaults for values used when constructing a TarHeader instance.

| Name | Description |
| ---- | ----------- |
| userId | *System.Int32*<br>Value to apply as a default for userId. |
| userName | *System.String*<br>Value to apply as a default for userName. |
| groupId | *System.Int32*<br>Value to apply as a default for groupId. |
| groupName | *System.String*<br>Value to apply as a default for groupName. |

### Size

Get/set the entry's size.

*System.ArgumentOutOfRangeException:* Thrown when setting the size to less than zero.

### SIZELEN

The length of the size field in a header buffer.

### TMAGIC

The magic tag representing a POSIX tar archive. (would be written with a trailing NULL)

### TypeFlag

Get/set the entry's type flag.

### UIDLEN

The length of the user id field in a header buffer.

### UNAMELEN

The length of the user name field in a header buffer.

### UserId

The entry's user id.

#### Remarks

This is only directly relevant to unix systems. The default is zero.

### UserName

The entry's user name.

### Version

The entry's version.

*System.ArgumentNullException:* Thrown when attempting to set Version to null.

### VERSIONLEN

The length of the version field in a header buffer.

### WriteHeader(outBuffer)

'Write' header information to buffer provided, updating the <a href="#tarheader.checksum">TarHeader.Checksum</a>.

| Name | Description |
| ---- | ----------- |
| outBuffer | *System.Byte[]*<br>output buffer for header information |


## TarInputStream

The TarInputStream reads a UNIX tar archive as an InputStream. methods are provided to position at each successive entry in the archive, and the read each entry as a normal input stream using read().

### Constructor(inputStream, blockFactor)

Construct a TarInputStream with user specified block factor

| Name | Description |
| ---- | ----------- |
| inputStream | *System.IO.Stream*<br>stream to source data from |
| blockFactor | *System.Int32*<br>block factor to apply to archive |

### Constructor(inputStream)

Construct a TarInputStream with default block factor

| Name | Description |
| ---- | ----------- |
| inputStream | *System.IO.Stream*<br>stream to source data from |

### Available

Get the available data that can be read from the current entry in the archive. This does not indicate how much data is left in the entire archive, only in the current entry. This value is determined from the entry's size header field and the amount of data already read from the current entry.

#### Returns

The number of available bytes for the current entry.

### CanRead

Gets a value indicating whether the current stream supports reading

### CanSeek

Gets a value indicating whether the current stream supports seeking This property always returns false.

### CanWrite

Gets a value indicating if the stream supports writing. This property always returns false.

### CopyEntryContents(outputStream)

Copies the contents of the current tar archive entry directly into an output stream.

| Name | Description |
| ---- | ----------- |
| outputStream | *System.IO.Stream*<br>The OutputStream into which to write the entry's data. |

### currentEntry

Current entry being read

### Dispose(System.Boolean)

Closes this stream. Calls the TarBuffer's close() method. The underlying stream is closed by the TarBuffer.

### entryFactory

Factory used to create TarEntry or descendant class instance


## EntryFactoryAdapter

Standard entry factory class creating instances of the class TarEntry

### CreateEntry(headerBuffer)

Create an entry based on details in headerBuffer

| Name | Description |
| ---- | ----------- |
| headerBuffer | *System.Byte[]*<br>The buffer containing entry details. |

#### Returns

A new <a href="#icsharpcode.sharpziplib.tar.tarentry">ICSharpCode.SharpZipLib.Tar.TarEntry</a>

### CreateEntry(name)

Create a <a href="#icsharpcode.sharpziplib.tar.tarentry">ICSharpCode.SharpZipLib.Tar.TarEntry</a> based on named

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name to use for the entry |

#### Returns

A new <a href="#icsharpcode.sharpziplib.tar.tarentry">ICSharpCode.SharpZipLib.Tar.TarEntry</a>

### CreateEntryFromFile(fileName)

Create a tar entry with details obtained from fileName

| Name | Description |
| ---- | ----------- |
| fileName | *System.String*<br>The name of the file to retrieve details from. |

#### Returns

A new <a href="#icsharpcode.sharpziplib.tar.tarentry">ICSharpCode.SharpZipLib.Tar.TarEntry</a>

### ICSharpCode.SharpZipLib.Tar.TarInputStream.entryOffset

Number of bytes read for this entry so far

### ICSharpCode.SharpZipLib.Tar.TarInputStream.entrySize

Size of this entry as recorded in header

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Flush

Flushes the baseInputStream

### ICSharpCode.SharpZipLib.Tar.TarInputStream.GetNextEntry

Get the next entry in this tar archive. This will skip over any remaining data in the current entry, if there is one, and place the input stream at the header of the next entry, and read the header and instantiate a new TarEntry from the header bytes and return that entry. If there are no more entries in the archive, null will be returned to indicate that the end of the archive has been reached.

#### Returns

The next TarEntry in the archive, or null.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.GetRecordSize

Get the record size being used by this stream's TarBuffer.

#### Returns

TarBuffer record size.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.hasHitEOF

Flag set when last block has been read


## IEntryFactory

This interface is provided, along with the method <a href="#setentryfactory(icsharpcode.sharpziplib.tar.tarinputstream.ientryfactory)">SetEntryFactory(ICSharpCode.SharpZipLib.Tar.TarInputStream.IEntryFactory)</a>, to allow the programmer to have their own <a href="#icsharpcode.sharpziplib.tar.tarentry">ICSharpCode.SharpZipLib.Tar.TarEntry</a> subclass instantiated for the entries return from <a href="#getnextentry">GetNextEntry</a>.

### CreateEntry(headerBuffer)

Create a tar entry based on the header information passed

| Name | Description |
| ---- | ----------- |
| headerBuffer | *System.Byte[]*<br>Buffer containing header information to create an an entry from. |

#### Returns

Created TarEntry or descendant class

### CreateEntry(name)

Create an entry based on name alone

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>Name of the new EntryPointNotFoundException to create |

#### Returns

created TarEntry or descendant class

### CreateEntryFromFile(fileName)

Create an instance based on an actual file

| Name | Description |
| ---- | ----------- |
| fileName | *System.String*<br>Name of file to represent in the entry |

#### Returns

Created TarEntry or descendant class

### ICSharpCode.SharpZipLib.Tar.TarInputStream.inputStream

Stream used as the source of input data.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.IsMarkSupported

Return a value of true if marking is supported; false otherwise.

#### Remarks

Currently marking is not supported, the return value is always false.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.IsStreamOwner

Get/set flag indicating ownership of the underlying stream. When the flag is true <a href="#close">Close</a> will close the underlying stream also.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Length

The length in bytes of the stream

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Mark(markLimit)

Since we do not support marking just yet, we do nothing.

| Name | Description |
| ---- | ----------- |
| markLimit | *System.Int32*<br>The limit to mark. |

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Position

Gets or sets the position within the stream. Setting the Position is not supported and throws a NotSupportedExceptionNotSupportedException

*System.NotSupportedException:* Any attempt to set position

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Read(buffer, offset, count)

Reads bytes from the current tar archive entry. This method is aware of the boundaries of the current entry in the archive and will deal with them appropriately

| Name | Description |
| ---- | ----------- |
| buffer | *System.Byte[]*<br>The buffer into which to place bytes read. |
| offset | *System.Int32*<br>The offset at which to place bytes read. |
| count | *System.Int32*<br>The number of bytes to read. |

#### Returns

The number of bytes read, or 0 at end of stream/EOF.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.readBuffer

Buffer used with calls to 
```
Read()
```


### ICSharpCode.SharpZipLib.Tar.TarInputStream.ReadByte

Reads a byte from the current tar archive entry.

#### Returns

A byte cast to an int; -1 if the at the end of the stream.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.RecordSize

Get the record size being used by this stream's TarBuffer.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Reset

Since we do not support marking just yet, we do nothing.

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Seek(offset, origin)

Set the streams position. This operation is not supported and will throw a NotSupportedException

| Name | Description |
| ---- | ----------- |
| offset | *System.Int64*<br>The offset relative to the origin to seek to. |
| origin | *System.IO.SeekOrigin*<br>The <a href="#system.io.seekorigin">System.IO.SeekOrigin</a> to start seeking from. |

#### Returns

The new position in the stream.

*System.NotSupportedException:* Any access

### ICSharpCode.SharpZipLib.Tar.TarInputStream.SetEntryFactory(factory)

Set the entry factory for this instance.

| Name | Description |
| ---- | ----------- |
| factory | *ICSharpCode.SharpZipLib.Tar.TarInputStream.IEntryFactory*<br>The factory for creating new entries |

### ICSharpCode.SharpZipLib.Tar.TarInputStream.SetLength(value)

Sets the length of the stream This operation is not supported and will throw a NotSupportedException

| Name | Description |
| ---- | ----------- |
| value | *System.Int64*<br>The new stream length. |

*System.NotSupportedException:* Any access

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Skip(skipCount)

Skip bytes in the input buffer. This skips bytes in the current entry's data, not the entire archive, and will stop at the end of the current entry's data if the number to skip extends beyond that point.

| Name | Description |
| ---- | ----------- |
| skipCount | *System.Int64*<br>The number of bytes to skip. |

### ICSharpCode.SharpZipLib.Tar.TarInputStream.tarBuffer

Working buffer

### ICSharpCode.SharpZipLib.Tar.TarInputStream.Write(buffer, offset, count)

Writes a block of bytes to this stream using data from a buffer. This operation is not supported and will throw a NotSupportedException

| Name | Description |
| ---- | ----------- |
| buffer | *System.Byte[]*<br>The buffer containing bytes to write. |
| offset | *System.Int32*<br>The offset in the buffer of the frist byte to write. |
| count | *System.Int32*<br>The number of bytes to write. |

*System.NotSupportedException:* Any access

### ICSharpCode.SharpZipLib.Tar.TarInputStream.WriteByte(value)

Writes a byte to the current position in the file stream. This operation is not supported and will throw a NotSupportedException

| Name | Description |
| ---- | ----------- |
| value | *System.Byte*<br>The byte value to write. |

*System.NotSupportedException:* Any access


## TarOutputStream

The TarOutputStream writes a UNIX tar archive as an OutputStream. Methods are provided to put entries, and then write their contents by writing to this stream using write().
 public
### Constructor(outputStream, blockFactor)

Construct TarOutputStream with user specified block factor

| Name | Description |
| ---- | ----------- |
| outputStream | *System.IO.Stream*<br>stream to write to |
| blockFactor | *System.Int32*<br>blocking factor |

### Constructor(outputStream)

Construct TarOutputStream using default block factor

| Name | Description |
| ---- | ----------- |
| outputStream | *System.IO.Stream*<br>stream to write to |

### assemblyBuffer

'Assembly' buffer used to assemble data before writing

### assemblyBufferLength

current 'Assembly' buffer length

### blockBuffer

single block working buffer

### buffer

TarBuffer used to provide correct blocking factor

### CanRead

true if the stream supports reading; otherwise, false.

### CanSeek

true if the stream supports seeking; otherwise, false.

### CanWrite

true if stream supports writing; otherwise, false.

### CloseEntry

Close an entry. This method MUST be called for all file entries that contain data. The reason is that we must buffer data written to the stream in order to satisfy the buffer's block based writes. Thus, there may be data fragments still being assembled that must be written to the output stream before this entry is closed and the next entry written.

### currBytes

bytes written for this entry so far

### currSize

Size for the current entry

### Dispose(System.Boolean)

Ends the TAR archive and closes the underlying OutputStream.

#### Remarks

This means that Finish() is called followed by calling the TarBuffer's Close().

### Finish

Ends the TAR archive without closing the underlying OutputStream. The result is that the EOF block of nulls is written.

### Flush

All buffered data is written to destination

### GetRecordSize

Get the record size being used by this stream's TarBuffer.

#### Returns

The TarBuffer record size.

### isClosed

Flag indicating wether this instance has been closed or not.

### IsEntryOpen

Get a value indicating wether an entry is open, requiring more data to be written.

### IsStreamOwner

Get/set flag indicating ownership of the underlying stream. When the flag is true <a href="#close">Close</a> will close the underlying stream also.

### Length

length of stream in bytes

### outputStream

the destination stream for the archive contents

### Position

gets or sets the position within the current stream.

### PutNextEntry(entry)

Put an entry on the output stream. This writes the entry's header and positions the output stream for writing the contents of the entry. Once this method is called, the stream is ready for calls to write() to write the entry's contents. Once the contents are written, closeEntry()  be called to ensure that all buffered data is completely written to the output stream.

| Name | Description |
| ---- | ----------- |
| entry | *ICSharpCode.SharpZipLib.Tar.TarEntry*<br>The TarEntry to be written to the archive. |

### Read(buffer, offset, count)

read bytes from the current stream and advance the position within the stream by the number of bytes read.

| Name | Description |
| ---- | ----------- |
| buffer | *System.Byte[]*<br>The buffer to store read bytes in. |
| offset | *System.Int32*<br>The index into the buffer to being storing bytes at. |
| count | *System.Int32*<br>The desired number of bytes to read. |

#### Returns

The total number of bytes read, or zero if at the end of the stream. The number of bytes may be less than the count requested if data is not avialable.

### ReadByte

Read a byte from the stream and advance the position within the stream by one byte or returns -1 if at the end of the stream.

#### Returns

The byte value or -1 if at end of stream

### RecordSize

Get the record size being used by this stream's TarBuffer.

### Seek(offset, origin)

set the position within the current stream

| Name | Description |
| ---- | ----------- |
| offset | *System.Int64*<br>The offset relative to the origin to seek to |
| origin | *System.IO.SeekOrigin*<br>The <a href="#system.io.seekorigin">System.IO.SeekOrigin</a> to seek from. |

#### Returns

The new position in the stream.

### SetLength(value)

Set the length of the current stream

| Name | Description |
| ---- | ----------- |
| value | *System.Int64*<br>The new stream length. |

### Write(buffer, offset, count)

Writes bytes to the current tar archive entry. This method is aware of the current entry and will throw an exception if you attempt to write bytes past the length specified for the current entry. The method is also (painfully) aware of the record buffering required by TarBuffer, and manages buffers that are not a multiple of recordsize in length, including assembling records from small buffers.

| Name | Description |
| ---- | ----------- |
| buffer | *System.Byte[]*<br>The buffer to write to the archive. |
| offset | *System.Int32*<br>The offset in the buffer from which to get bytes. |
| count | *System.Int32*<br>The number of bytes to write. |

### WriteByte(value)

Writes a byte to the current tar archive entry. This method simply calls Write(byte[], int, int).

| Name | Description |
| ---- | ----------- |
| value | *System.Byte*<br>The byte to be written. |

### WriteEofBlock

Write an EOF (end of archive) block to the tar archive. An EOF block consists of all zeros.
