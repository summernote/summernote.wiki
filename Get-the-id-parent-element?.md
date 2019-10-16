Hi! I want add to elfinder call from summernote and i dont know how do it, i have this code 
////////////////////////////////////////////////////////////////////////////////////////////
       $.extend($.summernote.plugins, {
            /**
             * @param {Object} context - context object has status of editor.
             */
            'elfinder': function (context) {
                var self = this;
                
                // ui has renders to build ui elements.
                //  - you can create a button with `ui.button`
                var ui = $.summernote.ui;
    
                // add elfinder button
                context.memo('button.elfinder', function () {
                    // create button
                    var button = ui.button({
                        contents: '<i class="note-icon-picture"/> Imagemanager',
                        tooltip: 'elfinder',
                        click: function () {
                            $.ajax({
                                url: 'index.php?route=common/summernote&token=' + getURLVar('token'),
                                method: "GET",
                                dataType: 'html',
                                success: function(html) {
                                    $('body').append('<div id="modal-imagemanager" class="modal">' + html + '</div>');
                                    
                                    $('#modal-imagemanager').modal('show');                         
                                }
                            });
                        }
                    });
    
                    // create jQuery object from button instance.
                    var $elfinder = button.render();
                    
                    return $elfinder;
                });
    
                // This methods will be called when editor is destroyed by $('..').summernote('destroy');
                // You should remove elements on `initialize`.
                this.destroy = function () {
                    this.$panel.remove();
                    this.$panel = null;
                };
            }
    
        });

/////////////////////////////////////////////////////////////////////////////////////////
When i call elfinder from button, i can't get id my textarea, because call summernote get from class ".summernote", but i have a few textarea and in callback "context" no id there is no id to which I could make a binding for further work. how to get in this case the identifier textarea?

this solution does not suit me
https://github.com/Studio-42/elFinder/wiki/Integration-with-Multiple-Summernote-(fixed-functions)
I call elfeinder another method 
$(document).ready(function() {
$('#elfinder').elfinder({});
});