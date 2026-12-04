include VERSION

source:
	[ -d collectd-pristine.git ] && rm -rf collectd-pristine.git || true # return true so we don't error out because the test condition fails
	# this is run from inside our collectd fork so we clone a clean copy to work off of
	git clone ../../ collectd-pristine.git
	pushd collectd-pristine.git ; \
	git archive --format tar --prefix=collectd-pristine/ HEAD | gzip > ../stackdriver-agent-$(PKG_VERSION).orig.tar.gz  ; \
	popd

TOPDIR=/root/rpmbuild

build: source
	[ -n "$(DIR_TO_RM)" ] && rm -rf "$(DIR_TO_RM)" || true # return true so we don't error out because the test condition fails
	rpmbuild --define "_topdir $(TOPDIR)" --define "_sourcedir $$(pwd)" --define "_srcrpmdir $$(pwd)" --define "package_version $(PKG_VERSION)" --define "build_num $(PKG_BUILD)" -ba stackdriver-agent.spec
	mkdir -p $(OUTPUT_DIR)
	cp $(TOPDIR)/RPMS/$(ARCH)/stackdriver-agent-*.rpm $(OUTPUT_DIR)/

ARCH ?= `uname -m`

OUTPUT_DIR ?= result

ifneq ($(findstring $(abspath $(OUTPUT_DIR)),$(CURDIR)),)
DIR_TO_RM :=  # Avoid trying to rm any prefix of the current directory.
else
DIR_TO_RM := $(OUTPUT_DIR)
endif

clean:
	rm -rf $(DIR_TO_RM) *rpm collectd-pristine collectd-pristine.git *.tar.gz
