![genomic context view](https://github.com/ncgr/lis_context_viewer/blob/master/img/userdoc/context_viewer1.png?raw=true)
A genome context is simply a region of a genome considered only with respect to the ordering and orientation of its annotated gene content. The primary visualization of a context in the tool is as a horizontal track in which triangular glyphs represent the genes in the order that they occur in the segment. Gene glyphs have a directionality that indicates the strand orientation of the gene with respect to the other genes in the segment. Horizontal lines connecting the gene glyphs reflect the physical intergenic distances with thickness.

Most significantly, the gene glyphs are assigned colors that reflect their memberships in gene families, providing a visual overview of which genes within and between tracks share significant similarity due to some homologous relationship between them. The association of each color with a gene family in the given view
is given in a Legend. Note that colors are only assigned to gene families represented by at least two different genes in the view; genes assigned to families that have no other representatives in the view are colored white but have solid outlines, while genes without family assignments appear as white with dashed outlines.

# Basic and Search Views
The context viewer is composed of two views: the basic view and the search view. The basic view is built from the genes in the subtree rooted at a given internal node of a phylotree. Each track in this view is centered on a gene from the subtree, the glyphs of which have thick black outlines. The search view is built from tracks that have similar gene family content to a query track.

## Tracks
The track labels have mouse over and click interactivity. If a track is moused over the intergenic distances between genes on the track are shown numerically, along with the names and positions of all genes in the segment. If a track is clicked a widget will appear with a variety of links including the option to use the selected track as the query track for a search.

## Genes
Gene glyphs have mouse over and click interactivity. If a glyph is moused over its name and genomic position are shown. If a gene is clicked a widget will appear with a variety of links related to the gene, such as a link to the source of the gene annotation.

## Legend
Clicking the legend button will show a widget with a legend of gene family names and their respective colors. Each family in the legend has mouse over and click interactivity. If a gene family is moused over all genes that do not belong to that family will be faded and the names and genomic position of the family members will be shown. If a gene family is clicked a widget will appear with a variety of links for the family and its members in the view.

## Parameters
Clicking the parameters button will show a widget that can be used to tune different aspects of the current view. In the basic view this is limited to the neighbors parameter, which is used to determine the size of the the tracks in the basic view and the size of the query track in the search view. Specifically, given a gene (the center of the track), the track is constructed by finding the n closest genes in both directions on the chromosome, where n is the neighbors parameter. For example, if the neighbors parameter is set to 5, then the length of the track would be 11: 1 for the center gene and 5 neighbors in both directions on the chromosome.

## Cookies and URL
The current session's parameters and color scheme are saved to a cookie. This means they will be persistent between uses of the viewer. Every change to the parameters is also reflected in the URL. This allows easy sharing of context views. Note: if parameters are specified in the URL they will overload any that are loaded from a cookie.

# Search View
A context search is performed by querying a database for tracks with similar gene family content to a query track. The result tracks found are then aligned to the query track using a sequence alignment. The search view displays the query track and the result track alignments.

## Parameters
The search view contains additional parameters not present in the basic view, specifically parameters for querying the database, for selecting the alignment algorithm used to align result tracks, for tuning the behavior of the alignment algorithms, and for ordering the alignments shown in the view.

As in the basic view, the query track is built from a center, or focus, gene by finding the genes the neighboring genes on the center's chromosome. Once the genes that make up the query track have been found, the families of those genes are then used to find other tracks with similar gene family content. The matched families parameter specifies the minimum number of families that must match between the query track and a track with similar gene family content in order for that similar track to be returned as a query result. The intermediate genes parameter specifies the maximum number of genes whose families do not belong to the set of query track families that may be between two genes with matched families in a result track.

The scroll input is used to "scroll" in either direction on the query track's chromosome. In other words, given a scroll distance and direction from the current focus gene, a new query is made with the track built around the new focus found with these parameters.

The context viewer uses sequence alignment algorithms to align each result track to the query track based on gene family content. The algorithm parameter is used to select the alignment algorithm: Smith-Waterman or the Repeat algorithm. The Repeat algorithm is a modification of Smith-Waterman that finds repeated matches. The match, mismatch, and gap parameters are use to tune these algorithms. The threshold parameter specifies the minimum score an alignment must have in order to be displayed. Note, the forward and reverse of each track are aligned to the query track. For Smith-Waterman, the orientation with the higher score is displayed. For the Repeat algorithm, all alignments are kept and displayed as related tracks. This has the advantage of nicely capturing inversions.

Lastly, the order parameter specifies the order in which the tracks will be displayed: by chromosome name or edit distance. The query track will always be the first track in the display, regardless of the selected ordering.

After a query or tuning the parameters, the number of result tracks returned by the query and the number of tracks with alignment scores high enough to be displayed is shown in a notification at the top of the page.

## Legend
The legend widget in the search view also contains a synteny dot plot widget. A plot can be loaded into the synteny widget by clicking the plot button at the right end of a track. The points in the plot represent genes whose families are the same as those of the query track. If the local tab is selected, the genes in the track are those of the selected track. If the global tab is selected, then the genes are all the genes from the selected track's chromosome whose families match those of the query track. The synteny widget is a quick way to identify interesting genomic content such as duplications and inversions. Note: clicking and dragging on a dot plot will highlight a region and then zoom in on it.

## Dot Plots
The dot plots tab shows all the local and global plots of the current view.
