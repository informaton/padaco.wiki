Several utility programs, written in C, are included in the _src_ subfolder.  These files must be compiled before they can be run.  Compilation instructions are included in the comment section of the relevant .c files.

# C files
## rawcsv2rawbin

### Description 
Utility program for converting .csv files with raw acceleration values to binary files that can be loaded much more efficiently, and thus quicker, than their .csv file formatted counterparts.

### Build instructions

gcc rawcsv2rawbin.c in_system.c rawtools.c tictoc.c -o rawcsv2rawbin

### Usage

* ./rawcsv2rawbin <rawfilename.csv> <rawfilename.bin>
* ./rawcsv2rawbin <pathname containing raw .csv files> <pathname to place raw .bin files>


### Example 1
.


## loadrawcsv

**loadrawcsv.c** - Dual C/Mex C file for loading .csv files with raw acceleration values; internally calls mxParseRawCSVFile.  Includes rawtools.h.  The file must be edited, prior to compilation, so that only one main function exists.  Either comment out the "int main(){}" or "void mexFunction(...)" depending if you want it to run in MATLAB or outside of MATLAB (e.g. the command terminal).

# H files
## loadraw 
#### Description
Mex file header that extends rawtools.h with one function.

#### Function
    mxArray * mxParseRawCSVFile(const char * csvFilename, bool);

## rawtools

### Defines

    define HEADER_LINES 11 //number of lines to skip
    define NUM_COLUMNS 9
    define NUM_COLUMNS_FAST 3

### Functions
    void parseFileHeader(FILE * fid, csv_header_t *header)
    float * parseRawCSVFile(const char * csvFilename, csv_header_t* fileHeader,bool loadFastOption)
    void parseFileHeader(FILE * fid, csv_header_t *header)
    float * parseRawCSVFile(const char * csvFilename, csv_header_t *, bool)
    bool write2bin(FILE *fid, csv_header_t*, float * data)
    bool writeRaw2Bin(char * rawCSVFilename, char * rawBinFilename)

### Types/Structs
#### csv_header_t
    typedef struct csv_header_t {
        int samplerate;
        time_t start;
        time_t stop;
        char firmware[10];
        char serialID[20];
        double duration_sec;    
     } csv_header_t;
#### bin_header_t
     typedef struct bin_header_t{
        uint8_t samplerate;
        time_t startTime;
        time_t stopTime;
        char firmware[10];
        char serialID[20];
        unsigned duration_sec:32;
        unsigned num_signals:8;
        unsigned sz_per_signal:8;
        unsigned sz_remaining:32;
     } bin_header_t;
