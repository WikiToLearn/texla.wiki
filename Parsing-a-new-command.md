So, how can I add quickly support for a new command?

Let's consider a command like this: 

`\command*[optional-arg]{text}`

The Python module to handle it will look like:

`
#modules with usefule commands
from . import utility 
from . import CommandParser
#Block base class
from .Block import *

class CommandBlock(Block):

	@staticmethod
	def parse(parser, tex, parent_block, options):
		env = options['env']
		star = options.get('star',False)
		block = MathBlock(env, star, tex, parent_block)
		logging.debug('MathBlock.parse_math_env @ env: %s', env)
		return block

        #constructor for the CommandBlock could have any number of arguments.
	def __init__(self,text, optional_arg, star, parent_block):
                #Only block_name, content and parent_block are mandatory for base class Block 
		super().__init__('command', text, parent_block)
		#Useful information are save in the attributes dictionary
		self.attributes['opt_arg'] = optional_arg
		self.attributes['content'] = text
		self.attributes['star'] = star

#parser_hooks is a dictonary used to tell the parser which commands this module 
#can handle and with which (static) method.
parser_hooks = {
	'command' : CommandBlock.parse
}
``


