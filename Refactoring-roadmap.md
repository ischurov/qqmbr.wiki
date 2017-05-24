I'm going to do some refactoring / splitting of the project in order to make an online service like `nbviewer` on top of it.

The following changes are planned so far:

- [ ] Provide more clear separation between different parts of the project: indent-based markup metalanguage (currently known as *MLQQ*, probably will be renamed to *indentml*), LaTeX-style language based on this metalanguage aimed on writing mathematical textbooks (*qqDoc*, probably renamed to *qqmath**), a system that can handle books in qqDoc/qqMath and create sites from them (multiple chapters, cross-references and so on — what currently *qqhtmlpreview* do, to be named **qqmathbook**) and possibly other parts. 
- [ ] The features of qqDoc are classified as *safe* or *unsafe*. Safe features are those that can be safely done server-side, like LaTeX-style processing: no arbitratry code execution involved here and no dangerous content produced (like arbitrary javascript), so the result can be hosted on third-party server. Examples of unsafe features are `\pythonfigure`, `\plotly` (due to arbitrary python code execution) or `\rawhtml` (due to possible XSS).

### qqdoc features 

<table>
<tr><th>Feature</th><th>Examples</th><th>Safety level</th></tr>
<td>Markdown-level markup</td>
<td>headings `\h?`, `\paragraph`, `\enumerate`, `\itemize`, `\em`. Proposed: `\href`</td>
<td>safe</td>
</tr>
<tr>
<td>LaTeX-level markup</td>
<td>`\eq`, `\equation`, `\align`, `\ref`, `\eqref`, enumeratable environments (like *Theorem 2*), `\proof`, `\figure`
</td>
<td>safe</td>
</tr>
<td>Dynamically generated figures</td>
<td>`\pythonfigure', `\plotly`</td>
<td>server-unsafe: arbitrary Python code execution.</td>
</tr>
<tr>
<td>Interactive features</td>
<td>snippets, quizzes</td>
<td>safe</td>
</tr>
<tr>
<td>Workaround features</td>
<td>\rawhtml</td>
<td>client-unsafe: XSS (unless javascript is sanitized)</td>
</tr>
</table>