EngineHelper

Holds Texture Cache, Initiates SDL components.
Cache is a std::map<std::string, TexturePtr> whereas TexturePtr is std::shared_ptr<Texture>.

EngineHelper::getInstance() to get the singleton instance.

Unused textures can be cleaned from cache.