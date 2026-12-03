# backendtools

Version 7.2.0

10 admin tools for extensions, pages, (backend) layouts, doktypes/modules, slug, redirects, files, images and links:
extension-list, recent pages and content elements, used (backend) layouts, pages with specific doctypes/modules, 
import redirects, check redirects, show where missing files are used and
where unused files in a file-storage are, show images with no title/alt-text and linklist.

You find the documentation for this extension at typo3.org:
https://docs.typo3.org/p/fixpunkt/backendtools/master/en-us/


Version 6.0:
- Version for TYPO3 12 and 13 LTS.
- Refactored with the rector-extension.
- Support for the gridelements-extension and switchableControllerActions dropped.
- Tool file-deletion (in uploads folder) deleted.
- Bugfix: replace-button for empty alt/title-tags fixed.
- "Flush TYPO3 and PHP Cache" must be clicked before first use.

Version 6.0.2:
- Source=target check added to redirects-check.
- Bugfix: styles added again.

Version 6.0.3:
- Access of the module changed from invalid value to "admin".
- Dashboard requirement removed. TYPO3 requirement changed from 12.5 to 12.4.

Version 6.0.4:
- Compatibility for PHP 8.4.

Version 6.0.5:
- Refactoring again.

Version 6.0.6:
- Bugfix: bottom-buttons are now working again.

Version 6.0.7:
- New home url: https://github.com/fixpunkt-com/backendtools

Version 6.1.0:
- New select option: language.
- New language added: german.

Version 6.1.2:
- Adding hash (jump mark) to urls.
- Bugfix: respect site-variants.

Version 6.2.0/2:
- New tool: show unused files in fileadmin-folder.
- Search for list-type only with CType 'list'.

Version 6.2.3/4/5/6:
- Possibility added, to delete files from the "unused files list".
- Possibility added, to select storages in the "unused files list".
- Bugfix: don’t ignore search-parameters when changing something.

Version 7.0.0:
- First version for TYPO3 14.

Version 7.0.2:
- Settings works now again.

Version 7.1.0:
- Deprecated methods replaced. Pressing "Flush TYPO3 and PHP Cache" is needed after update.

Version 7.2.0:
- New tool: show pages with specific doktypes and modules.