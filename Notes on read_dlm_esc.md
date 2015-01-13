

I submitted read_dlm_esc to the the Octave io package maintainer, and he correctly pointed out that it duplicates much of the functionality of csv2cell(). So, I recommended that he not accept the "patch".

However, since read_dlm_esc() seems to deal with a variable number of fields per line, and csv2cell() does not, I'll leave this repository up and available to all.

For more details, see the [Octave IO package forum on Savannah](http://savannah.gnu.org/patch/?8593)

Russ
